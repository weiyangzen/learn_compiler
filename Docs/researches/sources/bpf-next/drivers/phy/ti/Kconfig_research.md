# Research: sources/bpf-next/drivers/phy/ti/Kconfig

Source group: `group-002990-5c7dd2ff0b43`
Grouped report: `Docs/researches/groups/group-002990-5c7dd2ff0b43_research.md`

## `sources/bpf-next/drivers/phy/ti/Kconfig`
Purpose: Kconfig menu entries for TI PHY drivers in `drivers/phy/ti`.

Important symbols/configuration:
- Defines build options such as `PHY_DA8XX_USB`, `PHY_DM816X_USB`, `PHY_AM654_SERDES`, `PHY_J721E_WIZ`, `OMAP_CONTROL_PHY`, `OMAP_USB2`, `TI_PIPE3`, `PHY_TUSB1210`, `TWL4030_USB`, and hidden `PHY_TI_GMII_SEL`.
- Each option encodes platform dependencies (`ARCH_*`, `OF`, `COMMON_CLK`, `USB_SUPPORT`, etc.) and selected subsystems (`GENERIC_PHY`, `USB_PHY`, `REGMAP_MMIO`, `MUX_MMIO`, `MULTIPLEXER`).

Dependencies/integration:
- Directly controls which TI PHY objects in the sibling `Makefile` are built.
- Help text documents rough hardware scope: USB PHYs, SERDES, wrapper/WIZ, Ethernet GMII selector.

Risks:
- `PHY_TI_GMII_SEL` is tristate without a prompt, so it is intended to be selected indirectly; enabling expectations depend on other Kconfig logic outside this snippet.
- Some entries use `COMPILE_TEST`, so build coverage can exceed runtime-supported platforms.

Study notes:
- This file is build metadata only; it does not expose runtime ABI, but it is the authoritative source for symbol names and subsystem selections.
