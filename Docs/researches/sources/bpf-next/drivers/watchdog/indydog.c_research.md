# Research: sources/bpf-next/drivers/watchdog/indydog.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/indydog.c`
- Purpose/integration: Legacy miscdevice `/dev/watchdog` driver for SGI IP22 hardware using `sgimc` registers directly, outside the modern watchdog-core registration path.
- Key symbols/dependencies: `indydog_start/stop/ping()` toggle `SGIMC_CCTRL0_WDOG` and clear `sgimc->watchdogt`; single-open enforcement is via `indydog_alive`; reboot notifier stops the watchdog on halt/down.
- Risks/study notes: Timeout is fixed at 30 seconds with minimal ioctl surface; there is no watchdog core abstraction, no DT/ACPI discovery, and no per-device state; unexpected close semantics are controlled only by `nowayout`.
