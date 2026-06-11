# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi.h

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi.h`
- Purpose: shared interface definitions for the MediaTek HDMI PHY family.
- Important symbols: `struct mtk_hdmi_phy_conf` callback table; `struct mtk_hdmi_phy` runtime state including PLL clock, optional regulator, drive impedance, ibias values, and `tmds_over_340M`.
- Dependencies/integration: consumed by common driver and all SoC-specific HDMI files.
- Risks: shared mutable state is spread across callbacks, so backend implementations depend on consistent initialization order from the common driver.
- Study notes: this header is the best map of what SoC backends are allowed to customize.
