# Research: sources/bpf-next/drivers/clk/renesas/r8a774c0-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a774c0-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a774c0`, using the “E3/D3-style” PLL0-derived topology rather than the broader `PLL0-4` layout.
- Key symbols/config: core tree uses fixed-ratio synthetic clocks (`PLL0D4/D6/D8/D20/D24`, `PLL1D2`, `PE`, `OCO`) and special macros such as `DEF_FIXED_RPCSRC_E3`, `DEF_GEN3_PE`, `DEF_GEN3_RCKSEL`, `DEF_DIV6_RO`. Mode-pin decode uses only `MD19` with a 2-entry `cpg_pll_configs[]`.
- Dependencies: Gen3 CPG helpers plus `CPG_RCKCR`-backed divider/read-only clock support from the common headers.
- Integration role: `r8a774c0_cpg_mssr_init()` is simpler than many Gen3 files because there is no prohibited-setting table entry; it directly selects between two PLL3 ratios and calls `rcar_gen3_cpg_init(..., 0, cpg_mode)`.
- Risks/study notes: this file is the clearest example of the alternate Gen3 family where `r` can switch between `RINT` and `OCO`, and where “PE” companion clocks (`s0d6c`, `s3d1c`, etc.) feed modules. Study this when tracing E3/D3 clocking features rather than classic R-Car H3/M3 style trees.
