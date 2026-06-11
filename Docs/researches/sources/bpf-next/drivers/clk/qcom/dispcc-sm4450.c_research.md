# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm4450.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm4450.c`
- Purpose: SM4450 display clock controller with two Lucid Evo PLLs, split MDSS clock trees (`*_mdp1_*`, `*_rot1_*`, `*_vsync1_*`), always-on sleep/XO sources, two GDSCs, and three resets.
- Important symbols/configuration: both `disp_cc_pll0` and `disp_cc_pll1` use the same `disp_cc_pll0_config` (“600.0 MHz Configuration”); `disp_cc_mdss_ahb_clk_src` is fed from `disp_cc_pll1`; `disp_cc_sleep_clk_src` and `disp_cc_xo_clk_src` expose low-frequency always-on infrastructure clocks; `disp_cc_mdss_byte0_div_clk_src` uses a 4-bit divider.
- Dependencies: DT-parent indices are used heavily (`DT_BI_TCXO`, `DT_BI_TCXO_AO`, `DT_SLEEP_CLK`, DSI PHY outputs); framework dependencies include `clk_lucid_evo_pll_configure`, `qcom_branch_set_clk_en`, `qcom_cc_map`, and `qcom_cc_really_probe`.
- Integration role: this file maps SM4450 display register offsets to framework clock objects and keeps sleep/XO distribution alive before the clock controller is fully registered.
- Risks and study notes: the MDP frequency table lists multiple target rates while using the same divider field value in each entry, so correct behavior depends on parent PLL retuning rather than divider-only math; `disp_cc_xo_clk_src` intentionally uses the AO TCXO parent data instead of the normal TCXO path, which is easy to break during refactoring; no runtime PM or variant logic appears here, so the register layout is assumed fixed.
