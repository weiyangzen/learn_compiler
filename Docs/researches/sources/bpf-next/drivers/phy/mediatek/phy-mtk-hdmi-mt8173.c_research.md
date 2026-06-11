# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8173.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8173.c`
- Purpose: MT8173-specific HDMI PHY backend with its own PLL math and bias/impedance tuning rules.
- Important symbols: `mtk_hdmi_pll_set_rate()` chooses pre-dividers and TX settings from pixel clock, using common `hdmi_phy->ibias` and `ibias_up`; `mtk_hdmi_phy_8173_conf` advertises `CLK_SET_RATE_PARENT | CLK_SET_RATE_GATE`.
- Dependencies/integration: common HDMI framework supplies device fields and generic PHY plumbing; this file only implements SoC-specific clock/TMDS callbacks.
- Risks: `recalc_rate()` returns cached `pll_rate` instead of reconstructing hardware state; no explicit PLL lock/status polling; rate thresholds embed policy such as the 165 MHz impedance switch.
- Study notes: `determine_rate()` changes the requested parent clock depending on whether the pixel clock is above 74.25 MHz.
