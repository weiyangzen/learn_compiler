# Research: sources/bpf-next/drivers/watchdog/pnx4008_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pnx4008_wdt.c`
NXP PNX4008 watchdog driver with restart-handler support and direct timer/match/reset register programming on a fixed 13 MHz watchdog clock. The start path resets the counter, arms internal/external reset outputs, configures pulse width, and writes `MATCH0 = timeout * WDOG_COUNTER_RATE`; restart can choose “soft” vs “hard” semantics based on the reboot command string’s first character. Risks: the driver advertises `WDIOF_KEEPALIVEPING` but does not implement `.ping`, and it uses file-global `wdt_base`/`pnx4008_wdd`, so instance-safety is limited.
