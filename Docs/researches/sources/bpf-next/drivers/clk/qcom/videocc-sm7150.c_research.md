# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm7150.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm7150.c`
Purpose: SM7150 VideoCC driver for one Fabia PLL, iris/xo sources, several branches, and three GDSCs.

- Important symbols: `videocc_pll0_config`; `videocc_xo_clk_src` sourced from `DT_BI_TCXO_AO`; branch clocks for `mvs0`, `mvs1`, `mvsc`; `qcom_branch_set_clk_en(regmap, 0x984)` keeps XO clock alive.
- Dependencies: QCOM clock framework, Fabia PLL ops, RCG/branch/GDSC helpers, DT binding `qcom,sm7150-videocc.h`.
- Integration role: ties the video subsystem’s functional clocks to the common Qualcomm CC registration path and exports power domains for Venus/vcodec blocks.
- Risks: `videocc_parent_data_0` maps main/even/odd parents to the same PLL HW, so differentiation is encoded only by parent-map selector values; static globals are mutated in probe-time for always-on configuration.
- Study notes: naming differs (`videocc_*` instead of `video_cc_*`), but the common pattern remains descriptor-centric.
