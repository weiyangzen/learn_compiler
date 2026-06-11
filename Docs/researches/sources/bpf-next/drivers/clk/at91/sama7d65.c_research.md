# Research: sources/bpf-next/drivers/clk/at91/sama7d65.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/at91/sama7d65.c`
Purpose: full PMC description for SAMA7D65, including fractional PLLs, divider PLL outputs, ten master clocks, programmable clocks, peripheral clocks, and generated clocks. Important symbols: `enum pll_ids`, `enum pll_component_id`, `sama7d65_plls`, `sama7d65_mckx`, `sama7d65_periphck`, `sama7d65_gck`, plus layouts `pll_layout_frac/divpmc/divio`, `mck0_layout`, `programmable_layout`, and `sama7d65_pcr_layout`. Dependencies: AT91/Microchip PMC helpers from `pmc.h`, DT-provided `td_slck`, `md_slck`, `main_xtal`, syscon/regmap, and exported PMC indices such as `PMC_CPUPLL`, `PMC_MCK1`, `PMC_UTMI`. Integration/risk/study notes: `sama7d65_pmc_setup()` constructs the tree dynamically, allocating mux tables per MCK/GCK and storing them in `alloc_mem` for cleanup; correctness depends on table metadata (`ep_mux_table`, `pp_mux_table`, `pp_chg_id`, `safe_div`) staying consistent with hardware mux encoding, and some entries are marked critical because they feed CPU/DDR/timers.
