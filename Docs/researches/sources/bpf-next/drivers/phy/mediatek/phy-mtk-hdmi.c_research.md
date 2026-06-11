# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-hdmi.c`
- Purpose: common MediaTek HDMI PHY framework that instantiates the PHY, registers a PLL clock output, and delegates SoC-specific behavior through `mtk_hdmi_phy_conf`.
- Important symbols: `mtk_hdmi_phy_power_on/off()` wrap `clk_prepare_enable()` around per-SoC TMDS callbacks; `mtk_hdmi_phy_probe()` maps registers, gets `pll_ref`, registers the PLL clock, reads DT tuning values (`clock-output-names`, `mediatek,ibias`, `mediatek,ibias_up`), creates the PHY, optionally registers a regulator, and publishes an OF clock provider.
- Dependencies/integration: all SoC backends in this directory, common clock framework, generic PHY, optional regulator framework.
- Risks: `mediatek,ibias` and `mediatek,ibias_up` are read unconditionally for all compatibles in this subset; `conf` is treated as mutable though sourced from match data; failure checking only ensures TMDS callbacks exist, not every optional callback.
- Study notes: `pll_default_off` is used to clear any bootloader-enabled output stage before consumers start using the PHY.
