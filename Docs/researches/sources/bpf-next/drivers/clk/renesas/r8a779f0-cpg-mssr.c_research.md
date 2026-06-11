# Research: sources/bpf-next/drivers/clk/renesas/r8a779f0-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a779f0-cpg-mssr.c`
- Purpose: Gen4 CPG/MSSR for `r8a779f0`, focused on domain-specific peripheral clocks rather than the wider multimedia spread seen in `a0/g0/h0`.
- Key symbols/config: uses Gen4 PLL helper variants `DEF_GEN4_PLL_F9_24` / `V9_24`, many domain clocks (`S0D*_MM`, `*_RT`, `*_PER`, `*_HSC`), async peripheral clocks (`SASYNCPER`, `SASYNCRT`), and `SDSRC`/`RPCSRC` modeled as Gen4 base clocks.
- Dependencies: Gen4 framework and register layout; uses `CLK_EXTALR` vs `OCO` selection for `R`.
- Integration role: standard Gen4 init with prohibited-setting rejection, then `rcar_gen4_cpg_init`. `num_hw_mod_clks = 28 * 32` shows a much larger module-stop space than Gen3.
- Risks/study notes: naming encodes clock domains directly; understanding which suffix maps to which subsystem is essential when reading module assignments. This file is a good template for Gen4 “partitioned clock domain” naming.
