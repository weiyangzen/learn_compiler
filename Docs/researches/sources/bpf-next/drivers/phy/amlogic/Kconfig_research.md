# Research: sources/bpf-next/drivers/phy/amlogic/Kconfig

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/amlogic/Kconfig`
- Purpose: Amlogic PHY driver Kconfig menu entries for HDMI, USB2, USB3/PCIe combo, and MIPI D-PHY related blocks.
- Important symbols/config: defines `PHY_MESON8_HDMI_TX`, `PHY_MESON8B_USB2`, `PHY_MESON_GXL_USB2`, `PHY_MESON_G12A_MIPI_DPHY_ANALOG`, `PHY_MESON_G12A_USB2`, `PHY_MESON_G12A_USB3_PCIE`, `PHY_MESON_AXG_PCIE`, `PHY_MESON_AXG_MIPI_PCIE_ANALOG`, and `PHY_MESON_AXG_MIPI_DPHY`.
- Integration role: selects required core helpers such as `GENERIC_PHY`, `REGMAP_MMIO`, `MFD_SYSCON`, and `GENERIC_PHY_MIPI_DPHY` for the matching drivers built in the Amlogic subtree.
- Dependencies: almost all entries require `OF` and either `ARCH_MESON` or `COMPILE_TEST`; USB PHYs also depend on `USB_SUPPORT`.
- Risks/study notes: several entries default to `ARCH_MESON`, so these drivers tend to build by default on native Meson configs. This file is purely configuration metadata; implementation details are elsewhere.
