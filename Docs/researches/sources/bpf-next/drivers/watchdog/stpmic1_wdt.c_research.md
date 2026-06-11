# Research: sources/bpf-next/drivers/watchdog/stpmic1_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/stpmic1_wdt.c`
PMIC-backed watchdog driver for STPMIC1, using `regmap` writes to PMIC registers `WCHDG_CR` and `WCHDG_TIMER_CR`. Important symbols are `WDT_START`, `WDT_PING`, `PMIC_WDT_*_TIMEOUT`, `struct stpmic1_wdt`, and the straightforward ops `pmic_wdt_{start,stop,ping,set_timeout}` where timeout is encoded as `register = seconds - 1`. Integration is as a child platform device of an MFD parent providing `struct stpmic1`; risks are low, but behavior is tightly coupled to parent MFD setup and there is no hardware state reconciliation beyond default timeout initialization.
