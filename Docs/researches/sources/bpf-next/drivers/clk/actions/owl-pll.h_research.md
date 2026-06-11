# Research: sources/bpf-next/drivers/clk/actions/owl-pll.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-pll.h`
PLL metadata and instantiation macros. `struct clk_pll_table` maps encoded values to fixed rates; `struct owl_pll_hw` adds base frequency, bit positions, multiplier limits, optional delay, and optional table; macros create parented or parentless PLLs. Integration role is SoC PLL declaration, especially in S500/S700/S900 tables. Study note: `OWL_PLL_DEF_DELAY` is 50us unless overridden.
