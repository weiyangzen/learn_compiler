# Research: sources/bpf-next/drivers/watchdog/visconti_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/visconti_wdt.c`
Toshiba Visconti watchdog driver with fixed 2 MHz logical frequency achieved by programming a divider derived from the actual input clock. Main symbols are `WDT_CNT/MIN/MAX/CTL/CMD/DIV`, command constants `WDT_CMD_CLEAR` and `WDT_CMD_START_STOP`, and ops that program `WDT_MAX` from `timeout * VISCONTI_WDT_FREQ`, clear the counter before timeout updates, and compute time left from `WDT_CNT`. Integration is a straightforward DT platform driver with an enabled clock and watchdog core helpers; study risks are silent assumption that the divider cleanly realizes 2 MHz and no explicit validation of divider rounding effects.
