# Research: sources/bpf-next/drivers/watchdog/sunplus_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sunplus_wdt.c`
Sunplus watchdog driver for `sp7021`, using a small register interface with magic command values for stop/resume/lock/unlock and a 90 kHz source clock. Core logic is `sp_wdt_ping()` which either uses `WDT_CONMAX` for oversized requested timeouts or writes a 20-bit scaled count, `sp_wdt_restart()` for immediate restart, and the standard start/stop/get_timeleft ops on `struct sp_wdt_priv`. Integration relies on an enabled clock, shared reset control, DT matching, and watchdog core registration; a notable study point is that `get_timeleft()` returns raw shifted count rather than obvious seconds, so callers depend on watchdog core expectations and hardware encoding.
