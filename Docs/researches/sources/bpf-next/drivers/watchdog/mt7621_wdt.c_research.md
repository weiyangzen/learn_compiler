# Research: sources/bpf-next/drivers/watchdog/mt7621_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/mt7621_wdt.c`
Mediatek/Ralink MT7621 watchdog driver using timer registers plus a syscon/regmap reset-status source (`SYSC_RSTSTAT`, `WDT_RST_CAUSE`) and optional reset-control deassert. Core symbols are the `TMR1CTL_*` bits, `mt7621_wdt_set_timeout()` programming milliseconds into `TIMER_REG_TMR1LOAD`, and running-state detection through `TIMER_REG_TMR1CTL`. Integration is straightforward platform/DT watchdog-core registration, but `RALINK_WDT_TIMEOUT` is unused and probe initializes timeout with `watchdog_init_timeout(..., max_timeout, ...)`, so the effective default appears to become max timeout rather than the nominal 30 seconds.
