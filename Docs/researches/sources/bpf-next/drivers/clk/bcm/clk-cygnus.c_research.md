# Research: sources/bpf-next/drivers/clk/bcm/clk-cygnus.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-cygnus.c`
Purpose: Broadcom Cygnus clock topology definition for multiple iProc PLLs and ASIU clocks, registered through early DT hooks. Important symbols: macro shorthands like `REG_VAL`/`AON_VAL`/`ENABLE_VAL`, PLL descriptors `genpll`, `lcpll0`, `mipipll`, `audiopll`, channel arrays like `genpll_clk[]`, and ASIU descriptors `asiu_div[]` / `asiu_gate[]`. Dependencies: shared iProc helpers (`iproc_armpll_setup`, `iproc_pll_clk_setup`, `iproc_asiu_setup`) plus DT binding IDs in `bcm-cygnus.h`. Integration/risk/study notes: this file is configuration-heavy; the only algorithmic choice exposed here is `mipipll_vco_params[]`, which constrains valid VCO targets, while the rest maps hardware registers into generic iProc frameworks.
