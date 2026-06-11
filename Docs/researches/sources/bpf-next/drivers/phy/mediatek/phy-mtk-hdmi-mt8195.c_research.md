# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt8195.c`
- Purpose: MT8195 HDMI PHY backend with more complex PLL math, TMDS ratio switching for high rates, and a registered 5 V regulator control.
- Important symbols: `mtk_hdmi_pll_calc()` derives `txprediv/txposdiv/pcw/digital_div`; `mtk_hdmi_pll_drv_setting()` tunes bias and impedance by TMDS rate; `mtk_hdmi_phy_configure()` sets PLL rate from `opts->dp.link_rate`; `mtk_hdmi_pwr5v_regulator_ops` exposes `hdmi-pwr5v`.
- Dependencies/integration: uses common HDMI framework, `phy-mtk-hdmi-mt8195.h` register definitions, regulator core, and DP-style configure opts.
- Risks: configure path uses `opts->dp` for an HDMI PHY, so caller/callee contract is non-obvious; PLL math rejects rates outside 25–594 MHz; many reserved-bit writes and magic constants make hardware-porting risk high; no visible lock polling.
- Study notes: `tmds_over_340M` is latched during PLL calculation and later used to switch the HDMI 2.0 clock/data ratio.
