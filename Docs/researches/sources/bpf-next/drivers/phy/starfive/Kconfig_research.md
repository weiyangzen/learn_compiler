# Research: sources/bpf-next/drivers/phy/starfive/Kconfig

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/starfive/Kconfig`
- Purpose: Kconfig entries for StarFive JH7110 D-PHY RX/TX, PCIe/USB3 PHY, and USB2 PHY.
- Important symbols/config: `PHY_STARFIVE_JH7110_DPHY_RX`, `..._DPHY_TX`, `..._PCIE`, `..._USB`.
- Dependencies: mostly `HAS_IOMEM`; D-PHY options also select `GENERIC_PHY_MIPI_DPHY`; USB depends on `USB_SUPPORT`.
- Integration role: build gating for four StarFive sources.
- Risks/study notes: PCIe help explicitly mentions USB3 reuse, matching the driver’s mode-switch logic.
