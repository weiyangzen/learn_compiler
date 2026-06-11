# Research: sources/bpf-next/drivers/clk/renesas/r8a779g0-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a779g0-cpg-mssr.c`
- Purpose: Gen4 CPG/MSSR for `r8a779g0`, expanding the domain-specific clocking pattern with separate VIO/VC/HSC/video source clocks.
- Key symbols/config: adds `S0_VIO`, `S0_VC`, `S0_HSC`, `SV_VIP`, `SV_IR`, `VIO`, `VC`, and many domain-qualified outputs such as `S0D*_VIO`, `S0D*_VC`, `S0D*_HSC`, `VIOBUS*`, `VCBUS*`. Uses `DEF_GEN4_PLL_F8_25` / `V8_25`.
- Dependencies: standard Gen4 headers; no explicit critical-clock array is published in `cpg_mssr_info`, unlike most earlier files.
- Integration role: init matches the normal Gen4 mode-pin flow and prohibited-setting guard. The info struct sets `num_hw_mod_clks = 30 * 32` and the Gen4 register layout.
- Risks/study notes: the absence of `.crit_mod_clks` in the exported info is a visible behavioral difference. Study this file for how newer Gen4 SoCs express multiple internal performance domains directly in clock names.
