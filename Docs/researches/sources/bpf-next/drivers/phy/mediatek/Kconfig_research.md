# Research: sources/bpf-next/drivers/phy/mediatek/Kconfig

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/Kconfig`
- Purpose: Kconfig menu for MediaTek PHY drivers.
- Important symbols/configuration: `PHY_MTK_PCIE`, `PHY_MTK_XFI_TPHY`, `PHY_MTK_TPHY`, `PHY_MTK_UFS`, `PHY_MTK_XSPHY`, `PHY_MTK_HDMI`, `PHY_MTK_MIPI_CSI_0_5`, `PHY_MTK_MIPI_DSI`, `PHY_MTK_DP`; all `select GENERIC_PHY`.
- Dependencies/integration: each symbol encodes build-time dependencies like `COMMON_CLK`, `REGULATOR`, `OF_ADDRESS`, `HAS_IOMEM`, or `ARCH_MEDIATEK || COMPILE_TEST`.
- Risks: this file only controls build visibility; if new source files are added without new symbols or Makefile entries, they will be unreachable.
- Study notes: HDMI and MIPI DSI are split into common driver plus SoC-specific backends in later files.
