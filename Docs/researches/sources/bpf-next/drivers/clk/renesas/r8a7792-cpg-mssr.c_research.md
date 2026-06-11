# Research: sources/bpf-next/drivers/clk/renesas/r8a7792-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7792-cpg-mssr.c`
- Purpose: Gen2 clock description for `r8a7792`, a smaller SoC with fewer external inputs and a distinct PLL0 ratio model.
- Key symbols/config: only `extal` input, no `usb_extal`; core clocks are mostly fixed dividers with `qspi`, `sd`, `rcan`, `osc`, `r`. `cpg_pll_configs[]` has four fields per entry, carrying an extra PLL0 multiplier term compared with `7790/7791`.
- Dependencies: Gen2 CPG helpers and `r8a7792` DT binding IDs.
- Integration role: `r8a7792_cpg_mssr_init()` selects the PLL config and passes a divider argument of `3` to `rcar_gen2_cpg_init`, reflecting the documented PLL0 VCO/3 behavior.
- Risks/study notes: the comments explicitly distinguish PLL0 and PLL1 divisor semantics; this file is a compact example where reading the PLL table comments is necessary to understand why init uses `3` instead of `2`.
