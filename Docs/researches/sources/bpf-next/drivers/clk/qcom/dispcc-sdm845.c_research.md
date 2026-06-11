# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sdm845.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sdm845.c`
- Purpose: Qualcomm SDM845 DISP_CC provider. It declares one Fabia PLL, MDSS source clocks, branch gates, one divider chain for each DSI byte path, one GDSC, and one reset, then registers them through `qcom_cc_desc`.
- Important symbols/configuration: `disp_cc_pll0` is configured in probe with `l = 0x2c`, `alpha = 0xcaaa`; parent maps `disp_cc_parent_map_[0-4]` define the selectable DSI/DP/GPLL/TCXO sources; `ftbl_disp_cc_mdss_mdp_clk_src` and `ftbl_disp_cc_mdss_rot_clk_src` encode the performance points for core display engines.
- Dependencies: relies on DT clock IDs from `qcom,dispcc-sdm845.h`, external parents such as `bi_tcxo`, DSI PHY outputs, DP PHY outputs, and GCC GPLL display sources; uses common Qualcomm clock helpers like `qcom_cc_map`, `clk_fabia_pll_configure`, `qcom_cc_really_probe`.
- Integration role: this is the SoC-specific wiring layer between generic QCOM clock framework code and SDM845 display blocks (`mdp`, `rot`, `pclk*`, `byte*`, `dp_*`, `vsync`, `rscc`).
- Risks and study notes: several clocks are marked “Return the HW recalc rate for idle use case” and use `clk_byte2_ops`/`clk_pixel_ops`, so rate reads depend on hardware state rather than only cached tables; `disp_cc_mdss_dp_link_intf_clk` explicitly assumes reset divider state `0x3` (divide-by-4), which is a fragile hardware contract; probe hard-enables hardware clock gating via `regmap_update_bits(regmap, 0x8000, 0x7f0, 0x7f0)` without runtime-PM handling in this file.
