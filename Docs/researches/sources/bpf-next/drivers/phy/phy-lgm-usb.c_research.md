# Research: sources/bpf-next/drivers/phy/phy-lgm-usb.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-lgm-usb.c`
- Purpose: Intel LGM USB PHY driver using the legacy `usb_phy` subsystem, with extcon-driven cable/orientation state reflected into TCPC-style control registers and VBUS regulator state.
- Important symbols: `struct tca_apb`, reset name tables `PHY_RESETS` / `CTL_RESETS`, `phy_init()`, `phy_shutdown()`, `phy_set_vbus()`, worker `tca_work()`, and notifier hooks.
- Dependencies/integration: uses reset controls, a `vbus` regulator, workqueues, extcon state/properties via `usb_phy`, and `usb_add_phy_dev()` rather than the generic PHY provider API.
- Risks/study notes: several reset-control calls ignore return values. Runtime connection state is asynchronous through extcon/workqueue, and the driver has very little defensive handling beyond logging if polarity or VBUS updates fail.
