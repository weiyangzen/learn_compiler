# Research: sources/bpf-next/drivers/watchdog/sunxi_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sunxi_wdt.c`
Allwinner watchdog driver supporting several SoC register layouts through `struct sunxi_wdt_reg`, with timeout selection constrained to a sparse hardware-supported table from 1 to 16 seconds. Important functions are `sunxi_wdt_set_timeout()` using `wdt_timeout_map`, `sunxi_wdt_start()` configuring reset behavior then enabling the mode register, `sunxi_wdt_restart()` forcing the minimum timeout in a loop, and per-compatible register layouts carrying timeout shift and optional key value. Integration is DT-based platform registration with no explicit clock handling; risks are coarse timeout granularity, implicit timeout bumping when an unsupported value is requested, and variant-specific magic key requirements.
