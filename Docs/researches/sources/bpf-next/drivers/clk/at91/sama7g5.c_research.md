# Research: sources/bpf-next/drivers/clk/at91/sama7g5.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/at91/sama7g5.c`
Purpose: PMC initialization for SAMA7G5, the earlier sibling of SAMA7D65 with a smaller PLL/master-clock topology. Important symbols: `sama7g5_plls`, `sama7g5_mckx`, `sama7g5_periphck`, `sama7g5_gck`, shared PLL layouts, `mck0_characteristics`, `programmable_layout`, and `sama7g5_pcr_layout`. Dependencies: same `pmc.h` helper family, DT clocks `td_slck`, `md_slck`, `main_xtal`, and UTMI registration through `at91_clk_sama7g5_register_utmi()`. Integration/risk/study notes: the setup flow mirrors SAMA7D65 but with fewer PLL families and only MCK1-4 beyond `mck0`; `alloc_mem` tracks dynamically allocated mux tables, though unlike SAMA7D65 the success path does not free it here, so this code relies on one-time early-init lifetime rather than teardown.
