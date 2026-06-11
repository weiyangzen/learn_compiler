# Research: sources/bpf-next/drivers/watchdog/omap_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/omap_wdt.c`
TI OMAP watchdog-core driver with runtime PM, explicit posted-write polling, enable/disable magic sequences through `SPR`, and optional reset-cause reporting from platform data. Important functions are `omap_wdt_reload()`, `omap_wdt_enable()/disable()`, `omap_wdt_set_timer()`, and the PM-aware `start/stop/ping/set_timeout` methods guarded by a mutex. Notable risk: `early_enable` triggers `omap_wdt_start()` before registration and then again after registration, so the early-start path is duplicated and worth checking carefully.
