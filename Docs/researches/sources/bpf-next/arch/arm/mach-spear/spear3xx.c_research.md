# Research: sources/bpf-next/arch/arm/mach-spear/spear3xx.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-spear/spear3xx.c`
- Purpose: common SPEAr3xx support for base SSP/DMA platform data, static IO mappings, and timer clock parent configuration.
- Important symbols: exported globals `pl022_plat_data` and `pl080_plat_data`; `spear3xx_io_desc` defines two 16 MiB device windows; `spear3xx_timer_init()` initializes clocks and then calls `spear_setup_of_timer()`.
- Dependencies/integration: depends on external clock framework (`spear3xx_clk_init`, `clk_get_sys`, `clk_set_parent`) and PL080 signal helpers from local `pl080.h`.
- Risks/study notes: timer init hard-fails with `BUG()` if required clocks are absent; uses fixed parent `"pll3_clk"` string, so DT/clock naming mismatches are fatal.
