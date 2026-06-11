# Research: sources/bpf-next/drivers/watchdog/msc313e_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/msc313e_wdt.c`
Platform watchdog driver for MStar MSC313e using MMIO registers `REG_WDT_CLR`, `REG_WDT_MAX_PRD_{L,H}` and an input clock to convert seconds into hardware ticks. It integrates with the watchdog core via `watchdog_ops`, OF match `"mstar,msc313e-wdt"`, suspend/resume hooks, and `devm_watchdog_register_device()`. Main risk is lifecycle handling in `msc313e_wdt_settimeout()`: it rewrites timeout by calling `start()` again, which re-enables the clock without an explicit stop path first; also note the probe’s comma-expression assignments are valid but easy to misread.
