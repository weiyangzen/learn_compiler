# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi.h

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-dsi.h`
- Purpose: shared declarations for the MediaTek MIPI TX family.
- Important symbols: `struct mtk_mipitx_data` carries backend PLL ops and signal callbacks; `struct mtk_mipi_tx` stores register base, requested rate, drive strength, calibration codes, backend data, and `clk_hw`.
- Dependencies/integration: included by common and per-SoC MIPI TX files; exports backend data objects and common PLL helpers.
- Risks: no locking/state machine fields, so the code assumes PHY operations are serialized by consumers/framework.
- Study notes: `mipitx_drive` and `rt_code[]` are the DT/nvmem-derived tuning knobs that feed into SoC backends.
