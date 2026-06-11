# Research: sources/bpf-next/drivers/phy/ralink/Kconfig

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/ralink/Kconfig`
- Purpose: Kconfig entries for Ralink/MediaTek PHY drivers in this directory.
- Important symbols/config: `PHY_MT7621_PCI` enables the MT7621 PCIe PHY and selects `GENERIC_PHY` plus `REGMAP_MMIO`; `PHY_RALINK_USB` enables the Ralink USB PHY and selects `GENERIC_PHY` plus `MFD_SYSCON`.
- Dependencies/integration: both support `COMPILE_TEST`; the PCI PHY also requires `OF` when built for Ralink.
- Risks/study notes: build wiring is straightforward; the help text indicates broad SoC reuse, but the actual driver set is still platform-specific.
