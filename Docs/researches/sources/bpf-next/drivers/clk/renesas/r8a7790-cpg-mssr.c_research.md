# Research: sources/bpf-next/drivers/clk/renesas/r8a7790-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7790-cpg-mssr.c`
- Purpose: Gen2 CPG/MSSR definition for `r8a7790`, exposing a different clock model and using Gen2 registration/init hooks.
- Key symbols/config: `r8a7790_core_clks[]` uses Gen2 clock types (`CLK_TYPE_GEN2_*`) for derived clocks like `z`, `lb`, `adsp`, `sdh`, `sd0`, `sd1`, `qspi`, `rcan`, plus fixed-rate outputs and `DIV6P1` clocks. `cpg_pll_configs[8]` is indexed from mode pins 14/13/19 and passed to `rcar_gen2_cpg_init(..., 2, cpg_mode)`.
- Dependencies: `rcar-gen2-cpg.h` instead of Gen3/Gen4, DT IDs from `r8a7790-cpg-mssr.h`, reset mode-pin API.
- Integration role: `r8a7790_cpg_mssr_info` binds the Gen2 arrays, critical clocks (`RWDT`, `INTC-SYS`), and `rcar_gen2_cpg_clk_register`.
- Risks/study notes: note the Gen2-specific meaning of PLL tables and the comment that manual values refer to VCO outputs. This file is useful to contrast older Gen2 naming (`irqc`, `intc-sys`, `usb3.0`) and clock-generation conventions against later Gen3 files.
