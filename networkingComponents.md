# Networking Components in the Codebase

This project turns a Pico 2 W into a self-contained Wi-Fi access point for a
local backup-control web UI. The network side is intentionally small: the Pico
creates the wireless network, gives connecting devices an address, answers DNS
queries with its own AP address, and serves a browser UI over lwIP's built-in
HTTP server.

The main flow looks like this:

1. `server.c` initializes device state, GPIO state, the schedule store, and the
   CYW43 Wi-Fi chip.
2. The Pico enables AP mode as the network `nasPico`.
3. lwIP services are attached to the AP-side address `192.168.4.1/24`.
4. `dhcpserver.c` leases addresses to clients from `192.168.4.16` through
   `192.168.4.23`.
5. `dnserver.c` acts like a captive DNS server and resolves every queried name
   to `192.168.4.1`.
6. lwIP HTTPD serves `html_files/index.shtml` and handles custom JSON and CGI
   routes implemented in `server.c`.
7. The browser polls `/status`, saves schedule settings with `/schedule.cgi`,
   syncs local time with `/time.cgi`, toggles backup power with `/gpio.cgi`,
   and updates the visible page once per second.

## 1. Build-Time Web Content

The web UI starts in `html_files/index.shtml`, but the Pico firmware does not
read that file from a filesystem at runtime. During the CMake build,
`makefsdata.py` converts everything under `html_files/` into C arrays in
`htmldata.c`.

Important pieces:

- `CMakeLists.txt` defines a `generate_http_content` target.
- That target runs `makefsdata.py` whenever files under `html_files/` change.
- `makefsdata.py` emits `htmldata.c` with lwIP-compatible `fsdata_file`
  structures.
- `lwipopts.h` points lwIP HTTPD at that generated file with
  `#define HTTPD_FSDATA_FILE "htmldata.c"`.
- Static HTTP responses are generated with headers already included, so
  `FS_FILE_FLAGS_HEADER_INCLUDED` is used.

The result is that `index.shtml` and `success.txt` are compiled into flash as
part of the firmware image. When the HTTP server receives a matching request,
lwIP serves the bytes from `htmldata.c` directly.

## 2. Boot Order and Device State

`main()` in `server.c` sets up the non-network state before starting Wi-Fi.
This matters because the web UI exposes live device state immediately after the
HTTP server starts.

The boot sequence is:

1. Initialize stdio and wait briefly for USB serial.
2. Configure schedule persistence in the final flash sector.
3. Load the saved backup schedule or fall back to defaults.
4. Initialize the scheduler clock as unset.
5. Initialize the sync state machine as `IDLE`.
6. Configure the Raspberry Pi status input GPIO.
7. Configure the Raspberry Pi power-control output GPIO.
8. Start the CYW43 Wi-Fi stack.
9. Enable AP mode.
10. Start DHCP, DNS, CGI handlers, and HTTPD inside an lwIP critical section.
11. Enter the main polling loop.

The networking components are started only after the application state is ready.
That means a browser can immediately call `/status` and receive meaningful
values for power state, GPIO counters, schedule settings, backup result history,
and clock validity.

## 3. Wi-Fi Access Point Setup

The AP configuration lives near the top of `server.c`:

```c
static const char WIFI_SSID[] = "nasPico";
static const char WIFI_PASSWORD[] = "LuBrRaJaTh";

#define AP_ADDR_0 192
#define AP_ADDR_1 168
#define AP_ADDR_2 4
#define AP_ADDR_3 1
#define AP_MASK_0 255
#define AP_MASK_1 255
#define AP_MASK_2 255
#define AP_MASK_3 0
#define WIFI_CHANNEL 1
#define CYW43_AUTH_WPA2_AES_PSK (0x00400004)
```

Runtime setup happens in `main()`:

```c
if (cyw43_arch_init()) {
    printf("failed to initialise\n");
    return 1;
}

cyw43_arch_enable_ap_mode(WIFI_SSID, WIFI_PASSWORD, CYW43_AUTH_WPA2_AES_PSK);
cyw43_wifi_ap_set_channel(&cyw43_state, WIFI_CHANNEL);
```

This creates a WPA2-AES protected Wi-Fi network named `nasPico` on channel 1.
The code uses the Pico SDK's `pico_cyw43_arch_lwip_threadsafe_background`
architecture, so lwIP and CYW43 background work are integrated with the SDK.
The main loop later sleeps with `cyw43_arch_wait_for_work_until(...)`, which
lets network work proceed while the firmware periodically polls its own backup
state machine.

The AP-side address used by the rest of the code is `192.168.4.1` with netmask
`255.255.255.0`. That address is passed to DHCP and DNS and is printed for the
user:

```c
printf(
    "=== Connect to Wi-Fi '%s' and open http://%d.%d.%d.%d/\n",
    WIFI_SSID,
    AP_ADDR_0,
    AP_ADDR_1,
    AP_ADDR_2,
    AP_ADDR_3
);
```

From the user's perspective, the first step is joining the `nasPico` Wi-Fi
network, then opening `http://192.168.4.1/` if the captive portal flow does not
open the page automatically.

## 4. lwIP Concurrency Boundary

After creating the AP, `main()` wraps service initialization in:

```c
cyw43_arch_lwip_begin();
dhcp_server_init(&dhcp, &ip, &netmask);
dns_err = dnserv_init(&ip, DNS_SERVER_PORT, captive_dns_query_proc);
http_set_cgi_handlers(cgi_handlers, LWIP_ARRAYSIZE(cgi_handlers));
httpd_init();
cyw43_arch_lwip_end();
```

That boundary is important in the threaded/background CYW43 architecture. It
protects direct lwIP manipulation while UDP PCBs, CGI handlers, and HTTPD are
registered.

Once initialized, lwIP callbacks drive the actual packet handling:

- DHCP packets arrive on UDP port 67 and call `dhcp_server_process()`.
- DNS packets arrive on UDP port 53 and call `udp_recv_proc()` in `dnserver.c`.
- HTTP connections are handled by lwIP HTTPD, which calls the custom file and
  CGI hooks in `server.c`.

The main loop does not manually accept sockets. It only gives the background
network stack time to run:

```c
while (1) {
    sync_poll_state_machine();
    scheduled_backup_poll();
    cyw43_arch_wait_for_work_until(make_timeout_time_ms(100));
}
```

So networking is event/callback-driven, while application state transitions are
poll-driven.

## 5. DHCP Server

The DHCP server is implemented in `dhcpserver.c` and exposed by
`dhcpserver.h`.

The configured pool is small and fixed:

```c
#define DHCPS_BASE_IP (16)
#define DHCPS_MAX_IP (8)
```

With the AP address `192.168.4.1`, clients are assigned:

- `192.168.4.16`
- `192.168.4.17`
- `192.168.4.18`
- `192.168.4.19`
- `192.168.4.20`
- `192.168.4.21`
- `192.168.4.22`
- `192.168.4.23`

Each lease stores:

```c
typedef struct _dhcp_server_lease_t {
    uint8_t mac[6];
    uint16_t expiry;
} dhcp_server_lease_t;
```

The server listens on UDP port 67:

```c
void dhcp_server_init(dhcp_server_t *d, ip_addr_t *ip, ip_addr_t *nm) {
    ip_addr_copy(d->ip, *ip);
    ip_addr_copy(d->nm, *nm);
    memset(d->lease, 0, sizeof(d->lease));
    if (dhcp_socket_new_dgram(&d->udp, d, dhcp_server_process) != 0) {
        return;
    }
    dhcp_socket_bind(&d->udp, PORT_DHCP_SERVER);
}
```

### DHCPDISCOVER

When a client joins the AP, it broadcasts a DHCPDISCOVER. The server:

1. Copies the packet into a local `dhcp_msg_t`.
2. Finds DHCP option 53, the message type.
3. Looks for an existing lease with the same MAC address.
4. Otherwise finds an empty or expired lease slot.
5. Sets the offered client address by changing the final octet to
   `DHCPS_BASE_IP + lease_index`.
6. Writes a DHCPOFFER option into the response.

If the pool is full, the request is ignored rather than NACKed.

### DHCPREQUEST

When the client requests one of the offered addresses, the server:

1. Reads DHCP option 50, the requested IP address.
2. Checks that the first three octets match the AP subnet.
3. Checks that the requested final octet maps into the lease pool.
4. Allows the request if the slot is already assigned to the same MAC or empty.
5. Stores the MAC address if the lease was unused.
6. Updates the lease expiry.
7. Writes a DHCPACK option into the response.

The lease duration is 24 hours:

```c
#define DEFAULT_LEASE_TIME_S (24 * 60 * 60)
```

### Options Advertised to Clients

For both offers and acknowledgements, the server writes these key options:

- DHCP server identifier: `192.168.4.1`
- Subnet mask: `255.255.255.0`
- Router/gateway: `192.168.4.1`
- DNS server: `192.168.4.1`
- Lease time: 24 hours

This is what makes the Pico the center of the local network. Clients learn that
the Pico is their gateway and DNS resolver, even though the firmware is really
serving a local control page rather than routing to the internet.

## 6. Captive DNS Server

The DNS server is implemented in `dnserver.c`. It is initialized with:

```c
dns_err = dnserv_init(&ip, DNS_SERVER_PORT, captive_dns_query_proc);
```

`DNS_SERVER_PORT` is `53`, and the callback is:

```c
static bool captive_dns_query_proc(const char *name, ip4_addr_t *addr) {
    printf("DNS query: %s\n", name);
    IP4_ADDR(addr, AP_ADDR_0, AP_ADDR_1, AP_ADDR_2, AP_ADDR_3);
    return true;
}
```

This callback ignores the requested hostname and always returns
`192.168.4.1`. That is captive-portal behavior: if the phone or laptop asks for
`example.com`, `connectivitycheck.gstatic.com`, or another portal-detection
host, the DNS answer points back to the Pico.

Inside `dnserver.c`, `udp_recv_proc()` handles a DNS query like this:

1. Reject packets that are too small.
2. Reject packets that are already DNS responses.
3. Accept only one-question queries.
4. Parse the queried name into a dotted string.
5. Call the configured `query_proc`.
6. Allocate a response pbuf.
7. Copy the original query into the response.
8. Mark the DNS header as a response and authoritative answer.
9. Append one A-record answer with TTL 32 seconds.
10. Send the response back to the requesting IP and UDP port.

The answer uses DNS name compression with `0xC00C`, which points back to the
question name inside the DNS packet. The only answer type produced is an IPv4
A record.

## 7. HTTP Server

HTTP is served by lwIP's HTTPD:

```c
http_set_cgi_handlers(cgi_handlers, LWIP_ARRAYSIZE(cgi_handlers));
httpd_init();
```

The HTTP server has two sources of content:

- Generated static files from `htmldata.c`.
- Dynamic/custom responses from `fs_open_custom()` in `server.c`.

The relevant lwIP options are enabled in `lwipopts.h`:

```c
#define LWIP_HTTPD_CGI              1
#define LWIP_HTTPD_CUSTOM_FILES     1
#define LWIP_HTTPD_FILE_EXTENSION   1
```

### Static UI Files

The main UI lives at:

```text
/index.shtml
```

That file is compiled into `htmldata.c`, served with a `text/html` content
type, and includes all JavaScript inline. `success.txt` is also compiled into
the image and is used as the small successful response target for CGI actions.

### Captive Portal Redirect Paths

`fs_open_custom()` handles a few known captive-portal probe paths:

```c
if ((strcmp(name, "/hotspot-detect.html") == 0) ||
    (strcmp(name, "/site.shtml") == 0) ||
    (strcmp(name, "/library/test/success.html") == 0)) {
    ...
    file->data = PAGE_REDIRECT_RESPONSE;
    ...
}
```

Those requests receive:

```http
HTTP/1.0 302 Found
Location: /index.shtml
Cache-Control: no-store
```

Combined with the DNS server that resolves every hostname to the Pico, this
helps some operating systems discover that the AP has a local portal page.
The code does not implement every captive-portal URL used by every OS, so the
explicit fallback remains opening `http://192.168.4.1/`.

### Dynamic JSON Endpoints

The custom file hook also serves JSON for:

- `/status`
- `/schedule`

These are not files in `html_files/`; they are built at request time in
`server.c`.

`fs_open_json_response()` allocates a response buffer with `mem_malloc()`,
prepends an HTTP response header, stores the allocated pointer in
`file->pextension`, and returns it to lwIP. `fs_close_custom()` later frees
that buffer with `mem_free()`.

The JSON header disables caching:

```http
Cache-Control: no-store
Pragma: no-cache
Expires: 0
```

That is important because the web UI polls status every second and must see live
GPIO and state-machine updates.

## 8. CGI Command Endpoints

The project uses lwIP HTTPD CGI handlers for write-like browser actions. The
handler table is:

```c
static const tCGI cgi_handlers[] = {
    {"/sync.cgi", sync_request_cgi_handler},
    {"/gpio.cgi", gpio_request_cgi_handler},
    {"/auto-power-off.cgi", auto_power_off_request_cgi_handler},
    {"/time.cgi", time_request_cgi_handler},
    {"/schedule.cgi", schedule_request_cgi_handler},
};
```

Each CGI handler returns `"/success.txt"`, so lwIP completes the request by
serving the generated static `success.txt` file. The browser code mostly ignores
the body and refreshes state afterward.

### `/sync.cgi`

This starts a manual backup by calling `sync_request()`, which calls
`sync_start_backup_run("Manual backup started")`.

The current web UI does not call `/sync.cgi` directly; it uses `/gpio.cgi`
instead, because turning backup power on is the practical start action.

### `/gpio.cgi`

This controls the power-output GPIO and the backup state:

```text
/gpio.cgi?state=on
/gpio.cgi?state=off
/gpio.cgi?state=toggle
```

If `state=on`, the handler starts a manual backup run. If the power output is
currently off, `sync_start_backup_run()` turns it on by calling
`pi_power_output_set_enabled(1)`.

If `state=off` while a run is active, the handler cancels the run:

```c
sync_cancel_run("Backup cancelled by manual GPIO power-off");
```

If no run is active, it simply turns the output off and refreshes the idle
message.

### `/auto-power-off.cgi`

This stores the user's automatic power-off preference:

```text
/auto-power-off.cgi?enabled=1
/auto-power-off.cgi?enabled=0
```

The setting is held in RAM as `automatic_power_off_enabled`. It affects what
happens after the downstream Raspberry Pi reports `COMPLETE`:

- Enabled: power is removed immediately after a successful backup.
- Disabled: power stays on for the remaining backup window, tracked as a
  completed power hold.

### `/time.cgi`

The Pico has no real-time clock in this codebase, so the browser provides local
time:

```text
/time.cgi?localEpoch=<seconds>
```

The browser computes `localEpoch` as local wall-clock epoch seconds. The Pico
stores that value along with its current uptime, then derives current local time
by adding elapsed uptime seconds on later reads.

This clock is used for scheduled backups. Until the browser provides time,
`scheduler_clock_valid` is false and `scheduled_backup_poll()` will not trigger
a scheduled run.

### `/schedule.cgi`

This saves the daily backup schedule:

```text
/schedule.cgi?enabled=1&hour=2&minute=0
```

The handler validates:

- `enabled`: 0 or 1
- `hour`: 0 through 23
- `minute`: 0 through 59

Then it calls `backup_schedule_save()`, which updates the in-memory schedule,
resets the "already triggered this minute" marker, and persists the schedule to
flash if the reserved storage sector is available.

## 9. `/schedule` JSON

`/schedule` is a read endpoint for the saved schedule. It returns:

```json
{"enabled":false,"hour":2,"minute":0,"time":"02:00"}
```

The browser uses it during startup and after saving a schedule so the form and
summary text reflect the actual firmware state.

## 10. `/status` JSON

`/status` is the central UI endpoint. It gathers a snapshot of several pieces of
state:

- Current sync state and message.
- Status input GPIO pin, pad level, IRQ counters, and last decoded pulse.
- Power output GPIO pin, requested output state, and pad readback.
- Automatic power-off preference.
- Whether the Raspberry Pi has reported ready/alive.
- Current schedule settings.
- Whether the browser-provided clock is valid.
- Current local HH:MM if the clock is valid.
- Last backup result and message.

A representative response looks like this:

```json
{
  "state": "IDLE",
  "message": "Power control output is OFF",
  "statusInputPin": 18,
  "statusInputLevel": "LOW",
  "statusInputLevelValue": 0,
  "statusIrqCount": 0,
  "statusRiseCount": 0,
  "statusFallCount": 0,
  "statusDecodedCount": 0,
  "statusIgnoredWidthCount": 0,
  "statusNoRiseCount": 0,
  "statusLastPulseWidthUs": 0,
  "statusLastDecoded": "NONE",
  "powerOutputPin": 26,
  "powerOutput": "OFF",
  "powerOutputLevel": "LOW",
  "powerOutputLevelValue": 0,
  "autoPowerOff": true,
  "piReadyForSync": false,
  "scheduleEnabled": false,
  "scheduleHour": 2,
  "scheduleMinute": 0,
  "scheduleTime": "02:00",
  "clockValid": true,
  "currentLocalTime": "14:35",
  "lastBackupResult": "NEVER",
  "lastBackupMessage": "No scheduled backup has completed yet"
}
```

The JSON is built with `snprintf()` in `build_status_json()`. Most shared state
is copied under interrupt protection using `save_and_disable_interrupts()` so
the web request gets a consistent snapshot without racing GPIO interrupt
updates.

## 11. Browser UI Behavior

The user experience is controlled entirely by the inline JavaScript in
`html_files/index.shtml`.

On page load, `initializePage()` runs:

```javascript
async function initializePage() {
    await syncBrowserTime();
    await loadSchedule();
    await refreshStatus();
}
```

Then it starts two timers:

```javascript
setInterval(refreshStatus, 1000);
setInterval(syncBrowserTime, 60000);
```

So the page does three things:

- Sends browser local time to the Pico immediately and once per minute.
- Loads the saved schedule once during startup.
- Refreshes all live state once per second.

### Schedule Form

The schedule UI contains:

- A checkbox for enabling daily scheduled backup.
- A `type="time"` input for hour/minute.
- A save button.
- A status message paragraph for save feedback.

When the user clicks Save Schedule:

1. JavaScript validates the time input.
2. It disables the button.
3. It sends the latest browser time to `/time.cgi`.
4. It sends the schedule to `/schedule.cgi`.
5. It reloads `/schedule`.
6. It refreshes `/status`.
7. It re-enables the button.

This gives the firmware both the schedule and the current local clock needed to
evaluate it.

### Power Control

The power button text is derived from `/status`:

- If `powerOutput` is `OFF`, the button says `Start Backup on GPIO 26`.
- If `powerOutput` is `ON`, the button says
  `Cancel Backup and Power Off GPIO 26`.

Clicking it calls:

```javascript
const nextState = currentPowerOutput === "ON" ? "off" : "on";
await fetch(`/gpio.cgi?state=${nextState}`, { cache: "no-store" });
```

Then the page immediately refreshes `/status`.

### Automatic Power-Off

The automatic power-off checkbox mirrors the `autoPowerOff` value from
`/status`. Changing it calls:

```javascript
fetch(`/auto-power-off.cgi?enabled=${autoPowerOff.checked ? 1 : 0}`)
```

The page then refreshes status, so the visible checkbox and internal state are
reconciled with the firmware.

### Live Diagnostics

The UI exposes low-level diagnostics directly:

- Power-control GPIO number and readback.
- Status-input GPIO number and readback.
- Total GPIO IRQ count.
- Rising and falling edge counts.
- Number of decoded pulses.
- Number of ignored pulse widths.
- Number of falling edges seen without a preceding rising edge.
- Last pulse width and decoded meaning.

These values are useful because the networking UI is also the primary debugging
surface for the physical Raspberry Pi handshake.

## 12. Backup State Machine as Seen Through the Network

The networking layer does not perform the backup itself. It exposes controls and
state for the GPIO-driven backup state machine in `server.c`.

The user-visible states are:

- `IDLE`
- `WAITING_READY`
- `TRANSFERRING`
- `SUCCESS`
- `ERROR`
- `TIMEOUT`

The downstream Raspberry Pi reports status by pulse width on
`PI_STATUS_INPUT_GPIO`, currently GPIO 18:

- 8-12 ms: `ALIVE`
- 13-17 ms: `COMPLETE`
- 28-32 ms: `SYNCTHING_ERROR`
- 33-37 ms: `SYSTEM_ERROR`

The Pico drives the Raspberry Pi power-control output on GPIO 26.

From the web UI's point of view:

1. User clicks Start Backup.
2. Browser calls `/gpio.cgi?state=on`.
3. Firmware starts a run and drives GPIO 26 high.
4. `/status` changes to `TRANSFERRING` with a manual-backup message.
5. The downstream Pi eventually pulses GPIO 18.
6. The IRQ handler measures the pulse.
7. `sync_poll_state_machine()` consumes the decoded status.
8. `/status` begins returning the new state and message.
9. The browser's one-second poll updates the page.

If the Pi reports `COMPLETE`, the firmware enters `SUCCESS`, records the last
backup result, and either removes power or leaves it on depending on
`autoPowerOff`. If the Pi reports an error pulse or the backup window expires,
the firmware records an error/timeout and powers off.

## 13. Scheduled Backup Flow

Scheduled backups use the same network/UI controls but are triggered internally.

The key pieces are:

- The browser periodically sets firmware local time with `/time.cgi`.
- The schedule is saved with `/schedule.cgi`.
- `scheduled_backup_poll()` runs in the main loop.
- The schedule can be persisted in the last flash sector.

On every main-loop iteration, `scheduled_backup_poll()` checks:

1. Is scheduling enabled?
2. Has the browser supplied a valid local clock?
3. Is the current local minute equal to the scheduled minute?
4. Has this exact day/minute already triggered?
5. Is the sync state `IDLE`?
6. Is manual GPIO power currently off?

If all checks pass, it calls:

```c
sync_start_backup_run("Scheduled backup started")
```

From there, the behavior is the same as a manual backup. The browser discovers
the scheduled run on its next `/status` poll.

## 14. End-to-End User Experience

A typical session looks like this:

1. The user powers the Pico 2 W.
2. The Pico starts the `nasPico` WPA2 AP.
3. The user's phone or laptop joins the AP.
4. DHCP gives the device an address such as `192.168.4.16`.
5. DHCP also tells the device to use `192.168.4.1` as gateway and DNS.
6. If the device performs captive-portal detection, DNS points the probe host
   back to the Pico.
7. Matching portal probe paths are redirected to `/index.shtml`.
8. Otherwise the user opens `http://192.168.4.1/`.
9. lwIP HTTPD serves the compiled UI.
10. The page sends local time to the Pico.
11. The page loads the saved schedule.
12. The page begins polling `/status` once per second.
13. The user can save schedule settings, toggle automatic power-off, or start a
    backup.
14. CGI endpoints mutate firmware state.
15. `/status` exposes the new state back to the browser.
16. The UI updates text, controls, GPIO diagnostics, and backup result fields.

The whole experience is local to the Pico AP. There is no upstream internet
requirement and no external server. The browser is simply a convenient control
panel for firmware state exposed through lwIP HTTPD.

## 15. Component Responsibility Summary

| Component | File(s) | Responsibility |
| --- | --- | --- |
| Wi-Fi AP | `server.c` | Starts CYW43 AP mode as `nasPico`, WPA2-AES, channel 1. |
| lwIP config | `lwipopts.h`, `CMakeLists.txt` | Enables TCP, UDP, DHCP, DNS, CGI, custom files, and HTTPD content generation. |
| DHCP server | `dhcpserver.c`, `dhcpserver.h` | Leases `192.168.4.16`-`192.168.4.23` and advertises Pico as gateway/DNS. |
| DNS server | `dnserver.c`, `dnserver.h` | Answers every hostname with `192.168.4.1`. |
| HTTP static content | `html_files/`, `makefsdata.py`, `htmldata.c` | Compiles the web UI into firmware and serves it through lwIP HTTPD. |
| HTTP custom files | `server.c` | Serves `/status`, `/schedule`, and captive-portal redirects. |
| HTTP CGI commands | `server.c` | Handles backup start/cancel, schedule save, browser time sync, and auto power-off setting. |
| Browser UI | `html_files/index.shtml` | Polls status, sends user actions, displays schedule, backup state, power state, and diagnostics. |
| Backup state machine | `server.c` | Converts web actions and GPIO pulses into user-visible backup states. |

## 16. Mental Model

The easiest way to reason about the networking stack is:

```text
CYW43 AP mode
    creates the Wi-Fi network

DHCP server
    gives clients local addresses and tells them the Pico is DNS/gateway

DNS server
    points all names back to the Pico

lwIP HTTPD
    serves the compiled page and dispatches custom endpoints

CGI and JSON handlers
    translate browser actions into firmware state and firmware state into UI data

Browser JavaScript
    keeps the page synchronized with the Pico once per second
```

The AP gets the user onto the Pico's network. DHCP and DNS make the Pico easy to
find. HTTPD delivers the control panel. CGI routes let the page change firmware
state. JSON routes let the page observe firmware state. The resulting UI is a
live local dashboard for backup scheduling, Raspberry Pi power control, and GPIO
status diagnostics.
