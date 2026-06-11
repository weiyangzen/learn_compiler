# Research: sources/bpf-next/drivers/phy/allwinner/Kconfig

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/allwinner/Kconfig`
- Purpose: Allwinner-specific PHY Kconfig menu entries.
- Important symbols/config: defines `PHY_SUN4I_USB`, `PHY_SUN6I_MIPI_DPHY`, `PHY_SUN9I_USB`, and `PHY_SUN50I_USB3`, each with architecture/test gating and required subsystems like `RESET_CONTROLLER`, `USB_SUPPORT`, `COMMON_CLK`, or `OF`.
- Integration role: exposes the selectable build switches for the four Allwinner PHY drivers included in this work item. `PHY_SUN6I_MIPI_DPHY` also selects `GENERIC_PHY_MIPI_DPHY`.
- Dependencies: primarily `ARCH_SUNXI || COMPILE_TEST`; some drivers additionally require `HAS_IOMEM`, `EXTCON`, `POWER_SUPPLY`, or `REGMAP_MMIO`.
- Risks/study notes: help text makes the split clear: `sun4i` controls larger USB PHY blocks with OTG logic, `sun9i` controls individual host PHYs, `sun50i_usb3` is USB3 combo, and `sun6i_mipi_dphy` is display/camera focused.
