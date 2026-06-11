# Research: sources/bpf-next/drivers/watchdog/advantechwdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/advantechwdt.c`
- Purpose: legacy Advantech SBC watchdog using direct I/O port access, with software-configurable timeout written to the start port.
- Important symbols/config: module params `wdt_stop`, `wdt_start`, `timeout`, `nowayout`; `advwdt_ping` writes the timeout value directly to `wdt_start`, and `advwdt_disable` reads `wdt_stop`.
- Userspace API: miscdevice `/dev/watchdog` with magic close, `WDIOC_SETTIMEOUT` support via `advwdt_set_heartbeat`, and enable/disable operations in `WDIOC_SETOPTIONS`.
- Dependencies/integration: raw `request_region` ownership plus platform-device scaffolding, like `acquirewdt.c`; no `struct watchdog_device` usage.
- Risks: no probing and board manuals must be correct, especially because comments note some platforms use different stop ports. Timeout range is hard-limited to `1..63`; out-of-range values fall back to the default at probe time.
- Study notes: functional shape closely mirrors `acquirewdt.c`, but this hardware exposes a programmable timeout and uses `outb_p()` rather than pure read-based arm/stop behavior.
