# Research: sources/bpf-next/drivers/watchdog/ie6xx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/ie6xx_wdt.c`
- Purpose/integration: Platform watchdog driver for Intel Atom E6xx Super I/O-style I/O ports; registers a single global `watchdog_device` via `platform_driver`, with optional `debugfs` register dump support.
- Key symbols/dependencies: Hardware register sequencing hinges on `ie6xx_wdt_unlock_registers()`, `RR0/RR1`, `PV1/PV2`, `WDTCR`, `WDTLR`; module params `timeout`, `nowayout`, `resetmode`; depends on port I/O (`inb/outb/outl`), watchdog core, platform I/O resources, and `CONFIG_DEBUG_FS`.
- Risks/study notes: Driver state is global (`ie6xx_wdt_data`, `ie6xx_wdt_dev`), so it is effectively single-instance; critical writes require uninterrupted unlock sequences guarded by a spinlock; `ie6xx_wdt_stop()` returns raw `-1` instead of a standard errno and probe/remove rely on legacy `request_region`/manual cleanup.
