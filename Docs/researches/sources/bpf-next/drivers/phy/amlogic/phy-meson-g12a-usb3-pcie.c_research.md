# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-usb3-pcie.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-usb3-pcie.c`
- Purpose: combo PHY driver for G12A USB3/PCIe with one provider selecting mode through an OF phandle argument.
- Important symbols: two regmaps exist: normal MMIO `regmap` and synthetic CR-bus `regmap_cr` backed by `phy_g12a_usb3_pcie_cr_bus_{read,write}`. `phy_g12a_usb3_init()` performs USB3-specific workaround/tuning on CR-bus registers; PCIe mode mainly toggles `PHY_R0_PCIE_POWER_STATE` and reset.
- Dependencies: ref clock `"ref_clk"`, reset control array, generic PHY API, `dt-bindings/phy/phy.h` for `PHY_TYPE_USB3` and `PHY_TYPE_PCIE`.
- Integration role: OF translator `phy_g12a_usb3_pcie_xlate()` stores selected mode in `priv->mode` and returns the single PHY object, so later ops branch on the last requested mode.
- Risks: single shared `priv->mode` means concurrent USB3 and PCIe consumers are not supported. USB4/other modes are absent. CR-bus transactions rely on polling ACK with tight timeouts and no recovery beyond errors.
- Study notes: the CR-bus regmap abstraction is the main design trick; it lets later tuning use normal regmap helpers for the serialized register protocol.
