# Research: sources/bpf-next/drivers/clk/renesas/r8a779h0-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a779h0-cpg-mssr.c`
- Purpose: Gen4 CPG/MSSR for `r8a779h0`, closely related to `r8a779g0` but with more specialized source clocks and different PLL-derived buses.
- Key symbols/config: adds `PLL4_DIV5`, `IMPASRC`, `IMPBSRC`, `VIOSRC`, `VCSRC`, and corresponding outputs like `IMPAD1/4`, `IMPB`, `VIOBUSD1/2`, `VCBUSD1/2`. Uses four `ZC*` clocks instead of a single `Z0`. DT binding include path differs: `renesas,r8a779h0-cpg-mssr.h`.
- Dependencies: same Gen4 framework; the binding header path change is notable because it embeds `renesas,` in the filename.
- Integration role: standard Gen4 init with prohibited-setting rejection and `rcar_gen4_cpg_init`, plus `CLK_REG_LAYOUT_RCAR_GEN4`.
- Risks/study notes: compared with `g0`, clock naming is even more source-centric; the file is best read by grouping clocks into compute, peripheral, VIO, VC, and HSC domains rather than linearly. The module names using `a:b` syntax (`avb0:rgmii0`, `wdt1:wdt0`, `tsc2:tsc1`) are also a visible naming convention change.
