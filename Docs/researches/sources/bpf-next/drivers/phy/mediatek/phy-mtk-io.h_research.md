# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-io.h

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-io.h`
- Purpose: tiny register helper header used across MediaTek PHY drivers.
- Important symbols: `mtk_phy_clear_bits()`, `mtk_phy_set_bits()`, `mtk_phy_update_bits()`, and `mtk_phy_update_field()` with compile-time mask validation via `BUILD_BUG_ON_MSG`.
- Dependencies/integration: imported by HDMI, MIPI CSI, MIPI DSI, PCIe, and likely other MediaTek PHY drivers.
- Risks: assumes 32-bit MMIO accesses and contiguous constant field masks; no explicit barrier semantics beyond normal `readl/writel`.
- Study notes: `mtk_phy_update_field()` is the idiomatic field setter throughout the MediaTek code.
