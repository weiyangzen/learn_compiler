# Research: sources/bpf-next/drivers/watchdog/ts72xx_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/ts72xx_wdt.c`
Technologic Systems TS-72xx CPLD watchdog with two MMIO resources: one for control, one for feeding. Important elements are the discrete control values (`1,2,4,8` sec effective buckets), `ts72xx_wdt_settimeout()` which rounds requested values upward into those buckets, and `start/stop/ping` that write the feed value before programming the control register. Integration is a DT-matched platform driver with devm register mapping and watchdog core registration; the main study note is that effective timeout may differ materially from requested timeout, especially above 2 seconds.
