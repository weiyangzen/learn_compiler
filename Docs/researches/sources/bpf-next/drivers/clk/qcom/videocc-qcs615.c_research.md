# Research: sources/bpf-next/drivers/clk/qcom/videocc-qcs615.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-qcs615.c`
Purpose: QCS615 video clock controller exposing a single PLL, Venus core clocks, sleep clocking, two GDSCs, and resets.

Important symbols/configuration: `video_pll0` is an older-style default alpha PLL with explicit `alpha_en_mask`, VCO bits, and auxiliary outputs in the parent map. `video_cc_venus_clk_src` drives both `video_cc_vcodec0_core_clk` and `video_cc_venus_ctl_core_clk`. `video_cc_sleep_clk_src`/`video_cc_sleep_clk` model the sleep reference path. `vcodec0_gdsc` and `venus_gdsc` provide the power domains.

Dependencies/integration: Standard platform QCOM CC probe with driver data carrying PLL registration and one critical CBCR (`VIDEO_CC_XO_CLK` at `0xab8`).

Risks: The `video_cc_parent_data_1[]` table lists the same PLL hardware three times to represent main/aux/aux2 outputs; that matches the parent map but can be confusing because distinct outputs are not separate `clk_hw` objects here. Frequency-table entries like `4.5` divisors rely on the clock macro machinery and are easy to misread.

Study notes: Useful for comparing older Venus-style video blocks against newer MVS-oriented controllers. The parent-map modeling of multiple logical PLL outputs through one hardware object is the notable visible pattern.
