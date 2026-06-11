# Research: sources/bpf-next/drivers/clk/at91/clk-pll.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-pll.c`
Purpose: Classic AT91 PLL implementation for pre-sam9x60 hardware, covering prepare/unprepare, best divider/multiplier search, and restore checks. Important symbols are `struct clk_pll`, `clk_pll_get_best_div_mul()`, the layout constants (`at91rm9200_pll_layout`, `at91sam9g45_pll_layout`, etc.), and `at91_clk_register_pll()`. Dependencies are `regmap`, PLL characteristics from SoC code or DT parsing, and PMC status/register definitions. Integration role is to back `pllack`, `pllbck`, and related clocks in older SoC setup files and the DT-compat layer. Risks/study notes: `clk_pll_save_context()` and `clk_pll_restore_context()` call `clk_pll_ready()` with `PLL_REG(pll->id)` instead of the PLL ID, so the saved/restored status check looks wrong in the visible code.
