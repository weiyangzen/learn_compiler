# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi.c`
- Purpose: common MediaTek MIPI TX framework that registers the PLL clock, generic PHY, and optional calibration-data consumption.
- Important symbols: `mtk_mipi_tx_pll_set_rate()/recalc_rate()` just cache the requested `data_rate`; `mtk_mipi_tx_power_on/off()` delegate signal staging to SoC callbacks around PLL clock enable; `mtk_mipi_tx_get_calibration_datal()` parses three `u32` words from nvmem into five `rt_code` entries.
- Dependencies/integration: SoC data from match table, generic PHY, clock framework, optional nvmem cell `"calibration-data"`, OF clock provider.
- Risks: calibration parser silently ignores absent data and only validates `len >= 3 * sizeof(u32)`; helper name typo suggests low churn; runtime correctness depends on backend PLL ops interpreting cached `data_rate`.
- Study notes: the common layer is intentionally thin; almost all electrical behavior lives in the per-SoC backend files.
