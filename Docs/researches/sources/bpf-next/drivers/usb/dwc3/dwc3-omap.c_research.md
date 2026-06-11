# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-omap.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-omap.c`
- Purpose: TI OMAP/AM437x wrapper driver that manages wrapper IRQs, UTMI OTG mailbox state, extcon-driven ID/VBUS transitions, and child DWC3 population.
- Key symbols/config: `struct dwc3_omap`; wrapper offset indirection via `dwc3_omap_map_offset()` for AM437x; mailbox programming in `dwc3_omap_set_mailbox()` drives `IDDIG`, `VBUSVALID`, `SESSVALID`, `SESSEND`, plus optional `vbus` regulator.
- Dependencies/integration: depends on extcon notifiers for `EXTCON_USB` and `EXTCON_USB_HOST`, threaded IRQ handling for wrapper status bits, runtime PM, and `of_platform_populate()` to create the core.
- Risks/study notes: `complete()` PM callback unconditionally calls `extcon_get_state(omap->edev, ...)`, so extcon absence would need the surrounding lifecycle assumptions to hold; many wrapper offsets are manually derived by subtraction/addition, so studying register layout compatibility is important.
