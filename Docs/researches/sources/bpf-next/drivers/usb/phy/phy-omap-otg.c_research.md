# Research: sources/bpf-next/drivers/usb/phy/phy-omap-otg.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-omap-otg.c`
- Purpose: OMAP1 OTG controller shim that translates extcon ID/VBUS state into OTG control register outputs.
- Important symbols: `struct otg_device`, `omap_otg_ctrl`, `omap_otg_set_mode`, ID/VBUS notifier callbacks, `OMAP_OTG_*` bits.
- Dependencies/configuration: requires platform data `struct omap_usb_config` with an extcon name, MMIO resource 0, and extcon notifications for `EXTCON_USB_HOST` and `EXTCON_USB`.
- Integration role: not a full PHY; it drives the OMAP OTG control outputs according to externally detected cable state.
- Risks: only three cases are handled in `omap_otg_set_mode()`, and the function does not explicitly clear outputs for every combination beyond those branches. The file assumes extcon truth is authoritative.
- Study notes: very small glue file; it is best understood as extcon-to-register translation.
