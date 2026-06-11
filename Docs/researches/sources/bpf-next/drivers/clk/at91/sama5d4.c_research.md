# Research: sources/bpf-next/drivers/clk/at91/sama5d4.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/at91/sama5d4.c`
Purpose: SAMA5D4 PMC bring-up, structurally similar to SAMA5D3 but with a split between normal peripheral clocks and 32-bit bus (`h32mxck`) peripherals. Important symbols: tighter `mck_characteristics`, fixed-12MHz `plla_characteristics`, `sama5d4_pcr_layout`, `sama5d4_periphck`, and `sama5d4_periph32ck`. Dependencies: same AT91 PMC/syscon/DT stack as SAMA5D3, plus `at91_clk_register_h32mx()` and reuse of `sama5d3_pll_layout`. Integration/risk/study notes: `sama5d4_pmc_setup()` exports `PMC_MCK2` as `h32mxck`, feeds one peripheral group from `masterck_div` and another from `h32mxck`; the zeroed `range` means most rate validation is delegated to consumers/framework, and maintaining the split parent choice is important for correct bus topology.
