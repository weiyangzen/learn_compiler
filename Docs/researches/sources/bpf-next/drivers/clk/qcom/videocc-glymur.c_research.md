# Research: sources/bpf-next/drivers/clk/qcom/videocc-glymur.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-glymur.c`
Purpose: Glymur video clock controller. It models one TAYCAN_EKO_T PLL, multiple video MVS clocks, sleep/XO sources, GDSCs, resets, and a small hardware-specific register tweak hook.

Important symbols/configuration: `video_cc_pll0` is configured for 720 MHz. `video_cc_mvs0_clk_src` is the main performance source with several high rates; `video_cc_mvs0_div_clk_src`, `video_cc_mvs0c_div2_div_clk_src`, and `video_cc_mvs1_div_clk_src` are read-only dividers. Branch clocks expose MVS0/MVS0C/MVS1 plus freerun and shift clocks. `video_cc_mvs0_gdsc`, `video_cc_mvs0c_gdsc`, and `video_cc_mvs1_gdsc` describe power domains. `video_cc_glymur_driver_data` also marks critical CBCRs and installs `clk_glymur_regs_configure()` to set `CTRL_IN`.

Dependencies/integration: Standard QCOM CC platform probe with RPM-backed power handling (`use_rpm = true`). Uses alpha PLL support, GDSCs, resets, and driver-data hooks.

Risks: Some frequency table entries exceed the visible PLL’s configured 720 MHz nominal setup, so rate feasibility depends on dynamic PLL behavior or later reconfiguration outside the visible snippet. Divider ops are read-only, so rates are effectively hardware-defined downstream. The custom register poke at `0x9f24` is magic-number-heavy and hardware-specific.

Study notes: This file is a strong example of the “full-featured” video CC pattern: PLL + source RCGs + read-only dividers + GDSCs + resets + custom post-map programming.
