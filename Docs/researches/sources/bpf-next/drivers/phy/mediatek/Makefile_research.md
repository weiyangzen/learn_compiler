# Research: sources/bpf-next/drivers/phy/mediatek/Makefile

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/Makefile`
- Purpose: build wiring for MediaTek PHY objects.
- Important symbols/configuration: single-object drivers are direct `obj-$(CONFIG_...) += ...`; HDMI and MIPI DSI use composite objects (`phy-mtk-hdmi-drv.o`, `phy-mtk-mipi-dsi-drv.o`) assembled from common and SoC files.
- Dependencies/integration: determines final link units and therefore which helpers can be shared as normal C symbols instead of headers.
- Risks: every new SoC backend must be added here or it will never build.
- Study notes: DP, PCIe, TPHY, UFS, XSPHY, XFI are each standalone translation units in this subset.
