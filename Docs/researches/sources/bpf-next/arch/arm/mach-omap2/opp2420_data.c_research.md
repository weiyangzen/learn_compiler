# Research: sources/bpf-next/arch/arm/mach-omap2/opp2420_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/opp2420_data.c`
Purpose: legacy OMAP2420 PRCM rate table describing supported DPLL/divider configurations instead of modern OPP objects. Important symbol is `const struct prcm_config omap2420_rate_table[]`, ordered from fastest to slowest and ending with a zero sentinel; entries encode crystal rate, DPLL rate, MPU rate, multiple `CM_CLKSEL*` values, and SDRC refresh settings. Dependencies are `opp2xxx.h`, `sdrc.h`, and `clock.h`; integration role is older OMAP2 clock/PM code selecting one validated PRCM set. Risk/study note: comments explicitly call the format deprecated and incomplete, with missing voltage data and missing 19.2MHz sets.
