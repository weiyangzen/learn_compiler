# Research: sources/bpf-next/include/linux/phy/omap_control_phy.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/omap_control_phy.h`
- Purpose: TI OMAP control-module PHY helper API and register/bit definitions.
- Important symbols/config: `enum omap_control_phy_type`, `struct omap_control_phy`, USB mode enum `omap_control_usb_mode`, and register bit masks such as `OMAP_CTRL_DEV_*`, `OMAP_CTRL_PIPE3_*`, `OMAP_CTRL_USB2_PHY_PD`.
- Dependencies/integration: consumers call `omap_control_phy_power()`, `omap_control_usb_set_mode()`, and `omap_control_pcie_pcs()` when `CONFIG_OMAP_CONTROL_PHY` is enabled; otherwise stubs compile away.
- Risks/study notes: register fields are SoC-specific and easy to misuse across OMAP generations; the split between `USB2`, `DRA7USB2`, and `AM437USB2` types is important for power semantics.
