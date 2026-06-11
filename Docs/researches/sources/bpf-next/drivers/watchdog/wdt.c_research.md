# Research: sources/bpf-next/drivers/watchdog/wdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/wdt.c`
- Purpose: legacy ISA driver for ICS WDT500/501 cards with optional temperature/fan monitoring and interrupt-based fault reporting.
- Important symbols/config: module params `heartbeat`, `nowayout`, `io`, `irq`, `tachometer`, `type`; hardware helpers `wdt_ctr_mode/load`, watchdog ops `wdt_start/stop/ping`, status decoding via `wdt_get_status()`.
- Dependencies/integration: uses `wd501p.h` register map, direct port I/O, IRQ handler, reboot notifier, and miscdevices for watchdog and temperature.
- Risks: bypasses generic watchdog core; single-open via global bit only; `wdt_release()` leaves the open bit set on unexpected close, effectively locking the device while watchdog keeps running; hardware probing is manual and parameter-driven.
- Study notes: `type` gates which status bits are meaningful; interrupt path is mostly logging and optional software reboot, not normal keepalive handling.
