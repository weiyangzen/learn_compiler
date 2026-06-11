# Research: sources/bpf-next/drivers/usb/phy/phy-generic.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-generic.c`
- Purpose: “NOP”/generic USB transceiver implementation for simple or mostly autonomous PHYs, with optional reset GPIO, VBUS-detect GPIO, clocks, and regulators.
- Important symbols: `usb_phy_generic_register/unregister`, `usb_phy_gen_create_phy`, `usb_gen_phy_init/shutdown`, `nop_set_suspend`, `nop_set_vbus`, GPIO VBUS IRQ thread.
- Dependencies/configuration: depends on legacy `usb_phy` core, optional `main_clk`, `vcc`, `vbus`, `reset` and `vbus-detect` resources, and DT match `"usb-nop-xceiv"`.
- Integration role: common helper for simple PHY devices and an actual platform driver for autonomous transceivers. It is also directly invoked by the TUSB glue to register a generic PHY provider.
- Risks: behavior changes significantly depending on which optional resources are present. Suspend toggles power only when device wakeup is not enabled. VBUS regulator handling is binary enable/disable, not current-programmed.
- Study notes: distinguish the library-like helper `usb_phy_gen_create_phy()` from the standalone platform driver at the bottom.
