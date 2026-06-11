# Research: sources/bpf-next/drivers/watchdog/mtx-1_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/mtx-1_wdt.c`
Legacy miscdevice `/dev/watchdog` driver for an MTX-1 GPIO-toggled watchdog, built around a global singleton, a software timer, and a decrementing `ticks` counter. Key behavior lives in `mtx1_wdt_trigger()` toggling `gpiod`, `mtx1_wdt_start()/stop()`, and the old ioctl/write interface rather than watchdog core registration. Main risks are the singleton/global design, lack of modern watchdog-core integration, and the explicit `FIXME` in remove about queue-state locking.
