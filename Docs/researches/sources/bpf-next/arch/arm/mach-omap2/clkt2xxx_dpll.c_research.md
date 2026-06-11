# Research: sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_dpll.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_dpll.c`
Purpose: OMAP2-specific DPLL idle-policy hooks for the TI clock framework. Important symbols: `_allow_idle()`, `_deny_idle()`, `clkhwops_omap2xxx_dpll`. Dependencies/integration: operates through `clk_hw_omap`/`dpll_data` and CM helper functions. Risks/study notes: deliberately minimal; only autoidle policy is handled here, not rate programming.
