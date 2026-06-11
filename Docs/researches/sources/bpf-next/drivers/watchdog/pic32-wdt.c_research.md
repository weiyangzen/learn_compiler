# Research: sources/bpf-next/drivers/watchdog/pic32-wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pic32-wdt.c`
PIC32 watchdog driver for the standard WDT block, deriving timeout from postscaler and clock source fields in `WDTCON`, rejecting windowed-clear mode, and clearing reset cause through the reset controller region. Important helpers are `pic32_wdt_get_post_scaler()`, `pic32_wdt_get_timeout_secs()`, and `pic32_wdt_keepalive()` which writes the halfword clear key. As with `pic32-dmt.c`, the static global `pic32_wdd` makes this effectively singleton at the source level.
