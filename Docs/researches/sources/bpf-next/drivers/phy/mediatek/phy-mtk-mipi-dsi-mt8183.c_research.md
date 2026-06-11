# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8183.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi-mt8183.c`
- Purpose: MT8183-specific MIPI DSI TX backend with a different PLL register layout and optional calibration data application.
- Important symbols: `mtk_mipi_tx_pll_enable()/disable()` use `RG_DSI_PLL_POSDIV` bins and PCW in `MIPITX_PLL_CON0`; `mtk_mipi_tx_config_calibration_data()` fans `rt_code[5]` into per-lane registers; power-on/off callbacks manage bandgap, pad tie-low, switch controls, voltage reference, and clock-mode enable.
- Dependencies/integration: consumed via `mt8183_mipitx_data` by the common MIPI TX framework; optional `rt_code[]` comes from common nvmem parsing.
- Risks: rate bins top out at `>= 2 GHz` in code even though common determine-rate clamps to 1.6 GHz; calibration data programming is bit-serial and opaque without the hardware spec; comments around “Switch ON/OFF each Lane” reflect hardware switch semantics, not literal power.
- Study notes: unlike the mt8173 backend, this file does not use `prepare/unprepare` clock ops but plain `enable/disable`.
