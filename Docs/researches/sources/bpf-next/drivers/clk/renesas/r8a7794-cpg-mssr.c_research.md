# Research: sources/bpf-next/drivers/clk/renesas/r8a7794-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7794-cpg-mssr.c`
- Purpose: Gen2 CPG/MSSR for `r8a7794`, another trimmed SoC with a reduced PLL-config table and smaller module inventory.
- Key symbols/config: like `r8a7792`, it uses fixed-divider outputs and a short module list, but the PLL table only depends on mode pins 14 and 13 because the documented configurations all assume `MD19 = 1`.
- Dependencies: standard Gen2 clock/reset headers with `r8a7794` binding IDs.
- Integration role: `CPG_PLL_CONFIG_INDEX(md)` ignores `MD19`; init calls `rcar_gen2_cpg_init(..., 3, cpg_mode)` and publishes critical `RWDT`/`INTC-SYS`.
- Risks/study notes: because the mode-pin decode intentionally drops one bit, this file is easy to misread if you expect the 3-bit Gen2 pattern used by `7790/7791/7792`. The reduced module list also means gaps are intentional, not omissions.
