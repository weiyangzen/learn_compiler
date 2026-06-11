# Research: sources/bpf-next/drivers/clk/renesas/r8a77970-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a77970-cpg-mssr.c`
- Purpose: Gen3-like CPG/MSSR for `r8a77970`, with custom SD clock registration instead of the stock `DEF_GEN3_SDH/SD` helpers.
- Key symbols/config: introduces SoC-specific clock types `CLK_TYPE_R8A77970_SD0H` and `CLK_TYPE_R8A77970_SD0`, plus `cpg_sd0h_div_table[]` and `cpg_sd0_div_table[]`. `r8a77970_cpg_clk_register()` intercepts those types and calls `clk_register_divider_table()` on `CPG_SD0CKCR`.
- Dependencies: adds `<linux/clk-provider.h>` and `rcar-cpg-lib.h` for custom divider registration; still uses Gen3 init code and common `cpg_lock`.
- Integration role: `r8a77970_cpg_mssr_info` replaces the normal `cpg_clk_register` callback with `r8a77970_cpg_clk_register`, while init remains a straightforward mode-pin decode and `rcar_gen3_cpg_init`.
- Risks/study notes: this is the main file in the set where clock registration behavior is customized per-clock type. The divider tables and bit shifts (`8` for `sd0h`, `4` for `sd0`) are the critical hardware-facing details.
