# Research: sources/bpf-next/drivers/clk/at91/sam9x7.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/sam9x7.c`
Purpose: Expanded monolithic PMC setup for SAM9X7, reusing the sam9x60 PLL engine but adding multiple PLL families, PLL-derived mux tables, and a larger peripheral/GCK inventory. Important symbols are the `enum pll_ids`/`pll_type`, the descriptor matrix `sam9x7_plls[][3]`, `sam9x7_gck[]` with per-clock mux tables and ranges, and `sam9x7_pmc_setup()`. Dependencies are the modern PLL helpers, generic master/peripheral/system/generated/programmable helpers, `regmap`, dynamic `kmalloc` of mux tables, and DT parents `td_slck`, `md_slck`, `main_xtal`. Integration role is to build a multi-PLL provider where generated clocks can select from base parents plus PLL-specific sources encoded through non-identity mux tables. Risks/study notes: heap-allocated mux tables require manual tracking/cleanup on failure, and correctness depends on `clk-generated.c` handling non-identity mux tables properly.
