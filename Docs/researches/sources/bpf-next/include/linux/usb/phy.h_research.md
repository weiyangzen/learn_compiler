# Research: sources/bpf-next/include/linux/usb/phy.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/phy.h`
- Purpose: legacy/generic USB PHY abstraction spanning OTG state, charger detection, notifier delivery, low-level register I/O helpers, and PHY registration/get APIs.
- Important symbols: `enum usb_phy_interface`, `enum usb_phy_events`, `enum usb_otg_state`, `struct usb_phy_io_ops`, `struct usb_phy`, and helpers like `usb_phy_init()`, `usb_phy_set_power()`, `usb_get_phy()`, notifier registration, and type-string conversion.
- Dependencies/integration: bridges controllers, extcon, charger detection, DT lookup, and OTG; many functions are config-guarded behind `CONFIG_USB_PHY`.
- Risks/study notes: this is an older abstraction coexisting with newer generic PHY/typec frameworks; no-op/ERR_PTR stubs under config guards make runtime feature detection important.
