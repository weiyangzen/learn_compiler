# Research: sources/bpf-next/arch/arm/mach-omap2/clock.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clock.h`
Purpose: common mach-omap2 clock definitions for rate applicability flags, DPLL mode encodings, and exported setup helpers. Important symbols: `RATE_IN_*` masks, `CORE_CLK_SRC_*`, `OMAP2XXX/3XXX/4XXX_EN_DPLL_*`, `omap_clk_ll_ops`, `omap2_clk_setup_ll_ops()`, `ti_clk_init_features()`. Dependencies/integration: consumed by multiple OMAP2 clock source files and shared TI clock-provider code. Risks/study notes: these constants are the semantic glue for interpreting PRCM register values across SoC generations.
