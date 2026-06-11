# Research: sources/bpf-next/drivers/phy/realtek/Kconfig

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/realtek/Kconfig`
- Purpose: Kconfig entries for Realtek RTD USB2/USB3 PHY drivers.
- Important symbols/config: `PHY_RTK_RTD_USB2PHY` and `PHY_RTK_RTD_USB3PHY` both depend on `USB_SUPPORT` and select `GENERIC_PHY`, `USB_PHY`, and `USB_COMMON`.
- Dependencies/integration: guarded by `ARCH_REALTEK || COMPILE_TEST`.
- Risks/study notes: the config side is simple; both drivers are clearly positioned as PHY companions for Synopsys DWC3-based Realtek SoCs.
