# Research: sources/bpf-next/drivers/clk/renesas/r8a774a1-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a774a1-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR description for RZ/G2M (`r8a774a1`), mapping DT-visible core clocks plus module-stop clocks into the Renesas common clock framework.
- Key symbols/config: `r8a774a1_core_clks[]` builds the clock tree from `extal/extalr` through `PLL0-4`, `s0-s3`, SD/RPC clocks, and div6 clocks like `canfd`, `csi0`, `mso`, `hdmi`. `r8a774a1_mod_clks[]` assigns module IDs to parent clocks. `CPG_PLL_CONFIG_INDEX(md)` decodes mode pins 14/13/19/17 into `cpg_pll_configs[16]`.
- Dependencies: relies on `dt-bindings/clock/r8a774a1-cpg-mssr.h`, `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, and `rcar_rst_read_mode_pins()` from the reset block.
- Integration role: `r8a774a1_cpg_mssr_init()` validates the mode-pin combination, rejects prohibited entries via `extal_div == 0`, then calls `rcar_gen3_cpg_init(..., CLK_EXTALR, cpg_mode)`. `r8a774a1_cpg_mssr_info` exports arrays, critical clocks (`RWDT`, `INTC-AP`), and `rcar_gen3_cpg_clk_register`.
- Risks/study notes: correctness depends on exact parent/divider tables and module IDs matching hardware manuals/DT bindings; the prohibited-setting guard prevents silent overclocking. This file is a good baseline for “full” Gen3 SoCs with PLL0/1/2/3/4 and both SD/RPC programmable clocks.
