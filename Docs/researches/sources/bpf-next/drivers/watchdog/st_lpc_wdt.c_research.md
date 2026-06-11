# Research: sources/bpf-next/drivers/watchdog/st_lpc_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/st_lpc_wdt.c`
ST LPC watchdog driver built on a syscon-controlled LPC block, where the timer itself lives in MMIO and reset masking/type is controlled through another regmap described by compatible-specific `st_wdog_syscfg`. Key paths are `st_wdog_setup()` for syscfg reset routing, `st_wdog_load_timer()`, and simple start/stop/ping methods on a single static `st_wdog_dev`; probe validates `st,lpc-mode == ST_LPC_MODE_WDT`, enables the clock, derives `max_timeout` from clock rate, and registers the device. Integration depends on DT properties (`st,lpc-mode`, `st,syscfg`, optional `st,warm_reset`) and PM callbacks; the largest study risk is use of a global watchdog_device/static syscfg state rather than per-instance allocation.
