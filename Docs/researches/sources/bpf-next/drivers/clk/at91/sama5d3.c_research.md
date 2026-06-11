# Research: sources/bpf-next/drivers/clk/at91/sama5d3.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/at91/sama5d3.c`
Purpose: early PMC clock-tree registration for SAMA5D3 via `CLK_OF_DECLARE`, not a platform driver because TCB clocks are needed for clocksource before normal probing. Important symbols: `mck_characteristics`, `plla_characteristics`, `sama5d3_pcr_layout`, and the `sama5d3_systemck` / `sama5d3_periphck` tables define rate limits, PCR bit layout, clock names, IDs, and critical clocks (`ddrck`, `mpddr_clk`). Dependencies: DT `clock-names` entries `slow_clk` and `main_xtal`, syscon/regmap, and AT91 PMC helpers from `pmc.h`. Integration/risk/study notes: `sama5d3_pmc_setup()` builds main RC/XTAL/mainck, PLLA, UTMI, master clocks, USB/SMD, 3 programmable clocks, then system and peripheral clocks; error handling only frees `pmc_data`, assuming helper registration cleanup is framework-managed, and the hardcoded ID tables must stay aligned with `dt-bindings/clock/at91.h`.
