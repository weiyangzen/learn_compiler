# Research: sources/bpf-next/drivers/watchdog/eurotechwdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/eurotechwdt.c`
- Purpose: Legacy misc-device watchdog driver for Eurotech CPU-1220/1410/1420 boards through SMSC Super I/O programming and optional interrupt-on-timeout.
- Key symbols/config: module params `io`, `irq`, `ev`, `nowayout`; Super I/O helpers `eurwdt_unlock_chip()`, `eurwdt_activate_timer()`, timeout register programming in seconds, reboot notifier to disable watchdog on shutdown.
- Dependencies/integration: not watchdog-core based; uses direct port I/O, misc `/dev/watchdog`, raw ioctl handling, and interrupt handler that may call `emergency_restart()`.
- Risks/study notes: hardware probing is manual and parameter-driven; event mode `"int"` vs reboot changes output configuration; close semantics depend on magic `'V'`; no resource or state isolation for multiple devices.
