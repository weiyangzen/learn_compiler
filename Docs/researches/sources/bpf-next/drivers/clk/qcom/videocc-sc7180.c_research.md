# Research: sources/bpf-next/drivers/clk/qcom/videocc-sc7180.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sc7180.c`
Purpose: SC7180 video clock controller for a classic Venus/vcodec setup.

Important symbols/configuration: One FABIA PLL (`video_pll0`) feeds `video_cc_venus_clk_src`, which in turn drives `video_cc_vcodec0_core_clk` and `video_cc_venus_ctl_core_clk`. `venus_gdsc` and `vcodec0_gdsc` are simple power domains, with `vcodec0_gdsc` marked `HW_CTRL_TRIGGER`. Probe constructs a local `video_pll0_config`, configures the PLL, and force-enables `VIDEO_CC_XO_CLK` at register `0x984`.

Dependencies/integration: Uses `qcom_cc_map()` + `qcom_cc_really_probe()` rather than the simpler `qcom_cc_probe()`, because it needs explicit PLL setup first. Depends on FABIA PLL support and GDSCs.

Risks: PLL configuration is built imperatively inside probe rather than from a static `alpha_pll_config`, which is easy to miss when comparing with newer drivers. The always-on XO write is a raw `regmap_update_bits()` with a magic offset and no named clock object in the visible file.

Study notes: This is a useful older baseline for the video CC family: fewer abstractions, one PLL, one source RCG, a couple of branch clocks, and explicit probe-time hardware setup before framework registration.
