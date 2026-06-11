# Research: sources/bpf-next/drivers/phy/lantiq/Kconfig

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/lantiq/Kconfig`
- Purpose: Kconfig menu for Lantiq/Intel USB2 and PCIe PHY support on XWAY/VRX200/ARX300 families.
- Important symbols/configuration: `PHY_LANTIQ_VRX200_PCIE` and `PHY_LANTIQ_RCU_USB2`; both select `GENERIC_PHY`, and the PCIe entry also selects `REGMAP_MMIO`.
- Dependencies/integration: Architecture and OF/HAS_IOMEM gates mirror the SoC families supported by the corresponding drivers.
- Risks/study notes: The Kconfig help text already hints that the PCIe PHY is family-specific and that USB2 is RCU-module based.
