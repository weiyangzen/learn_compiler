# Research: sources/bpf-next/drivers/clk/renesas/r8a779a0-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a779a0-cpg-mssr.c`
- Purpose: first Gen4 file in the set, defining the much larger and more parameterized CPG/MSSR for `r8a779a0`.
- Key symbols/config: introduces `DEF_PLL` for `CLK_TYPE_GEN4_PLL2X_3X`, explicit PLL control-register offsets (`CPG_PLL20CR` etc.), Gen4 `Z`/`SD`/`RPC`/`OSC`/`MDSEL` macros, and a significantly larger module space (`num_hw_mod_clks = 15 * 32`). `reg_layout = CLK_REG_LAYOUT_RCAR_GEN4` selects a different register model.
- Dependencies: uses `rcar-gen4-cpg.h` instead of Gen2/Gen3, plus clock-provider headers required by the Gen4 layer.
- Integration role: init decodes only mode pins 14/13 into `rcar_gen4_cpg_pll_config`, then calls `rcar_gen4_cpg_init`. `r8a779a0_cpg_mssr_info` wires the Gen4 register callback and layout.
- Risks/study notes: this file marks a structural shift from prior generations: more synthesized source clocks, per-domain outputs (`VIP`, `VCBUS`, `ICU`, `CNNDSP`), and a wider hardware module bitmap. Good starting point for Gen4 study.
