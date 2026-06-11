# Research: sources/bpf-next/drivers/clk/qcom/camcc-sdm845.c

Source group: `group-001121-7578746c3b04`
Grouped report: `Docs/researches/groups/group-001121-7578746c3b04_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sdm845.c`
- Purpose: Qualcomm SDM845 camera clock-controller driver. It declares CAM_CC PLLs, rate generators (`clk_rcg2`), branch gates, GDSCs, the regmap description, and the platform `probe()` path that registers the whole camera clock tree.
- Important symbols/configuration: four FABIA PLLs (`cam_cc_pll0..3`) plus even postdiv outputs; a shared parent topology (`cam_cc_parent_map_0` / `cam_cc_parent_data_0`); many reused frequency tables for BPS, IFE, IPE, JPEG, LRME, MCLK, AHB, CPHY/CSID/timer clocks; six power domains (`bps_gdsc`, `ipe_0_gdsc`, `ipe_1_gdsc`, `ife_0_gdsc`, `ife_1_gdsc`, `titan_top_gdsc`); `cam_cc_sdm845_desc` ties clocks and GDSCs to `qcom_cc_map()` / `qcom_cc_really_probe()`.
- Dependencies/integration: depends on the common Qualcomm clock framework (`common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `gdsc.h`) and the DT binding IDs from `qcom,camcc-sdm845.h`; integration point is `compatible = "qcom,sdm845-camcc"`.
- Risks/quirks visible here: the file heavily reuses shared freq tables across multiple RCGs, so one table change can fan out widely; several RCGs intentionally use `clk_rcg2_shared_ops` and XO fallback because disabling must move memory clients to XO cleanly; many branch clocks have no explicit parent because they appear to gate fixed/voted paths rather than source-selecting them directly.
- Study notes: probe-time PLL setup mutates one local `alpha_pll_config` structure between calls, so understanding the final PLL state requires following the sequence in `cam_cc_sdm845_probe()` rather than only the declarations.
