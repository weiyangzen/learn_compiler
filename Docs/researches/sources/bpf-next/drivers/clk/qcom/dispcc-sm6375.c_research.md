# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm6375.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm6375.c`
- Purpose: SM6375 display clock controller for a simpler DSI-oriented MDSS topology: one Lucid PLL, AHB/byte/esc/MDP/ROT/PCLK/VSYNC trees, one GDSC, and core/RSCC resets.
- Important symbols/configuration: `disp_cc_pll0_config` is labeled 615 MHz; `disp_cc_mdss_mdp_clk_src` mixes GPLL0-based and PLL-based performance points; `disp_cc_sleep_clk` and `disp_cc_xo_clk` are both critical branches.
- Dependencies: uses DT indices for `bi_tcxo`, `gcc_disp_gpll0_clk`, and DSI PHY outputs; depends on `clk_lucid_pll_configure`, `qcom_cc_map`, `qcom_cc_really_probe`.
- Integration role: registers the SM6375 display clock graph and keeps essential low-frequency clocks alive via critical branch flags instead of explicit probe-time `qcom_branch_set_clk_en`.
- Risks and study notes: several frequency tables again reuse the same divider values across multiple nominal rates, so parent PLL frequency changes are part of the design; `disp_cc_mdss_pclk0_clk` lives at `0x1168` while most peer clocks live near `0x10xx`, which is a reminder that register blocks are not tightly contiguous and offsets should not be inferred by pattern.
