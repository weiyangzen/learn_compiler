# Research: sources/bpf-next/drivers/clk/qcom/videocc-sc7280.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sc7280.c`
Purpose: Qualcomm SC7280 VideoCC driver registering one Lucid PLL, two RCG sources, several branch clocks, and two GDSCs for the video block.

- Important symbols: `video_pll0_config` targets 400 MHz PLL programming; `video_cc_iris_clk_src` and `video_cc_sleep_clk_src` are the main programmable sources; `video_cc_sc7280_clocks[]` maps DT binding IDs to `clk_regmap`s; `mvs0_gdsc`/`mvsc_gdsc` model power domains.
- Dependencies: common QCOM clock framework helpers from `common.h`, PLL ops from `clk-alpha-pll.h`, branch/RCG helpers, GDSC support, and DT IDs from `qcom,videocc-sc7280.h`.
- Integration role: `video_cc_sc7280_probe()` maps MMIO via `qcom_cc_map()`, programs the PLL with `clk_lucid_pll_configure()`, then publishes clocks/power domains through `qcom_cc_really_probe()`.
- Risks: several `freq_tbl` entries share identical divider arguments while advertising different output rates, so correctness depends on hidden PLL post-rate behavior; no reset table is exposed; always assumes a single compatible and fixed register layout.
- Study notes: this is a compact “video island” clock controller pattern: parent maps, freq tables, branch gates, GDSCs, descriptor, OF match, probe.
