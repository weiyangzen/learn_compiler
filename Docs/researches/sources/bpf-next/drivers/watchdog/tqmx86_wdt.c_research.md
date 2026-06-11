# Research: sources/bpf-next/drivers/watchdog/tqmx86_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/tqmx86_wdt.c`
Minimal watchdog for TQMx86 PLD hardware, notable because once started it cannot be stopped and the hardware only accepts power-of-two second timeouts. The key behavior is `tqmx86_wdt_set_timeout()`, which rounds requested timeouts up to a power of two, encodes them with `ilog2()` plus a hardware offset, and writes `TQMX86_WDCFG`; `start()` just toggles `TQMX86_WDCS`. Integration is a simple platform I/O resource mapping with watchdog core registration; risk is user-visible timeout coercion and the absence of a stop op, which is legal only because the hardware model is one-way.
