# Research: sources/bpf-next/drivers/watchdog/acquirewdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/acquirewdt.c`
- Purpose: legacy miscdevice watchdog driver for Acquire SBC hardware controlled solely by two I/O ports.
- Important symbols/config: module params `wdt_stop`, `wdt_start`, and `nowayout`; hardware model is simple `inb_p(wdt_start)` to arm/ping and `inb_p(wdt_stop)` to disable. `WATCHDOG_HEARTBEAT` is fixed at 0 because the driver cannot discover/change jumper-selected timeout.
- Userspace API: implements `/dev/watchdog` with legacy `file_operations`, magic close via `'V'`, and watchdog ioctls for support, status, enable/disable, keepalive, and timeout query.
- Dependencies/integration: uses `miscdevice`, `platform_device_register_simple`, and `platform_driver_probe` as a lightweight registration shell around raw I/O port ownership via `request_region`.
- Risks: no hardware probing; wrong module params can hit arbitrary I/O ports. Timeout is hardware-jumpered and opaque to software, so reported timeout is not meaningful. `WDIOC_SETTIMEOUT` is unsupported.
- Study notes: this is an older non-framework watchdog style. Compare with newer `watchdog_device` drivers to see the migration path from ad hoc miscdevice implementations.
