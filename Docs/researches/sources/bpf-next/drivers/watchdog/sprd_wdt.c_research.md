# Research: sources/bpf-next/drivers/watchdog/sprd_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sprd_wdt.c`
Spreadtrum platform watchdog with explicit pretimeout interrupt support, dual clocks (`enable`, `rtc_enable`), register locking, and sleep-state integration. Core symbols are `SPRD_WDT_*` register/bit definitions, `sprd_wdt_load_value()` with busy-bit polling and split high/low load registers for timeout and pretimeout, the IRQ handler `sprd_wdt_isr()`, and `sprd_wdt_enable/disable/start/stop`. It integrates with the watchdog core as a devm-registered device plus PM suspend/resume; main risks are timeout/pretimeout coupling through shared hardware load programming and mandatory clock/IRQ availability.
