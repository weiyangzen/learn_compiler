# Research: sources/bpf-next/drivers/clk/qcom/dispcc-qcm2290.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-qcm2290.c`
- Purpose: older-style DISP_CC driver for QCM2290, exposing a compact DSI-oriented display clock controller with one GDSC and one reset.
- Important symbols/configuration: one default alpha PLL (`disp_cc_pll0`) using `spark_vco`; parents are described by `fw_name` strings instead of DT index slots; RCGs exist for `mdss_byte0`, `mdss_ahb`, `mdss_esc0`, `mdss_mdp`, `mdss_pclk0`, `mdss_vsync`, and `sleep_clk_src`; probe manually configures the PLL, enables an always-on XO branch at register `0x604c`, then calls `qcom_cc_really_probe()`.
- Dependencies/integration: depends on the common Qualcomm clock helpers and the DT binding `qcom,dispcc-qcm2290.h`; unlike newer files, it uses `qcom_cc_map()` plus manual setup rather than the higher-level `qcom_cc_probe()` or `driver_data`.
- Risks: the visible software model does not register an XO clock object even though probe force-enables the hardware XO branch, so software-visible clocks are not the whole always-on story; the PLL struct itself does not carry `.config`, making the probe-time configure call essential.
- Study notes: this file is useful for understanding the older Qualcomm CC bring-up sequence: map registers, configure PLL explicitly, force required branch enables, then register clocks/domains/resets.
