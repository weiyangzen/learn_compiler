# Research: sources/bpf-next/drivers/clk/renesas/rcar-gen4-cpg.c

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-gen4-cpg.c`
- Purpose: R-Car Gen4 registration backend, evolving the Gen3 model with multiple fractional PLL formats, richer Z-clock register placement, SDSRC interpretation, and shared SD/RPC helper reuse.
- Important symbols: fractional PLL support in `cpg_pll_8_25_*` and `cpg_pll_9_24_*`, register offsets for PLL1/2/3/4/6 CR0/CR1 pairs, `CPG_PLLxCR0_KICK` flow, and `cpg_z_clk_register()` that maps offsets into `FRQCRC0/FRQCRC1/FRQCRB`.
- Dependencies/integration: built atop `renesas-cpg-mssr` and `rcar-cpg-lib`; SoC-specific descriptor tables encode whether a PLL is fixed or variable fractional (`CLK_TYPE_GEN4_PLL_F8_25`, etc.).
- Behavioral notes: variable 8.25 PLLs can set rates; 9.24 variable PLLs are explicitly not supported and fall back to fixed-rate recalc-only behavior.
- Risks/study notes: register format differences across PLL types are easy to misuse; offset-based Z-clock register selection rejects offsets `>= 96`, so descriptor correctness matters.
