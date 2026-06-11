# Research: sources/bpf-next/drivers/watchdog/sp805_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sp805_wdt.c`
AMBA watchdog driver for ARM SP805, using a lock/unlock register scheme, optional clock/reset resources, and support for restart handling. Important logic sits in `wdt_setload()` which converts seconds to load counts while accounting for the SP805’s two-phase interrupt-then-reset behavior, `wdt_config()` for start/ping programming, `wdt_timeleft()`, and `wdt_restart()`. Integration uses AMBA matching, optional `clock-frequency` firmware property fallback, PM suspend/resume, and watchdog core helpers; study risks are the dependence on correct clock rate discovery and the split handling of “already running” hardware versus watchdog core state.
