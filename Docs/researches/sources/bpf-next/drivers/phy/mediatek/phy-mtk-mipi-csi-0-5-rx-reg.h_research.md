# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5-rx-reg.h

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5-rx-reg.h`
- Purpose: register map header for MediaTek MIPI CSI/CD-PHY RX v0.5.
- Important symbols/configuration: `MIPI_RX_ANA*`, `MIPI_RX_WRAPPER80_CSIXA`, and field macros for clock-mode selection, EQ tuning, reserve bits, reset mode, and byte-clock inversion.
- Dependencies/integration: used by `phy-mtk-mipi-csi-0-5.c`.
- Risks: header exposes raw hardware fields with limited semantic grouping; CSI0 vs CSI1/2 differences are encoded only by naming conventions in comments.
- Study notes: the opening comment is important because CSIXA/CSI0A vs CSI1A field names are easy to misuse.
