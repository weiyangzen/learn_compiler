# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt2701.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi-mt2701.c`
- Purpose: MT2701-specific HDMI PHY PLL/TMDS implementation used by the common HDMI framework.
- Important symbols: `mtk_hdmi_phy_pll_ops` implements prepare/unprepare/set_rate/recalc; `mtk_hdmi_phy_2701_conf` plugs those ops plus TMDS enable/disable callbacks into the shared driver.
- Dependencies/integration: depends on common `struct mtk_hdmi_phy` and register helpers from `phy-mtk-io.h`; linked into `phy-mtk-hdmi-drv.o`.
- Risks: PLL prepare/unprepare and TMDS enable/disable duplicate almost identical sequences, which can drift; `determine_rate()` is a stub that does not constrain or refine the request.
- Study notes: rate programming is mostly fixed-formula with coarse `pos_div` thresholds and fixed feedback/impedance constants.
