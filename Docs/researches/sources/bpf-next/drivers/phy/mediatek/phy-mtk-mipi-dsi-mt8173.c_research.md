# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8173.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8173.c`
- Purpose: MT2701/MT8173-specific MIPI DSI TX PLL and signal-control backend.
- Important symbols: `mtk_mipi_tx_pll_prepare()` calculates `txdiv/txdiv0/txdiv1`, powers bandgap/LDOs, writes PCW into `MIPITX_DSI_PLL_CON2`, and enables fractional mode; `mtk_mipi_tx_power_on_signal()` and `_off_signal()` toggle lane LDO outputs and pad tie-low.
- Dependencies/integration: exported `mt2701_mipitx_data` and `mt8173_mipitx_data` are consumed by the common MIPI TX driver.
- Risks: hardcoded 26 MHz reference clock and strict data-rate bins; no PLL-ready polling; prepare path contains most hardware sequencing, so failures after partial programming may leave state behind.
- Study notes: `mppll_preserve` differs between MT2701 and MT8173 and is surfaced through the shared data struct.
