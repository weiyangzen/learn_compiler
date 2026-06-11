# Research: sources/bpf-next/include/linux/usb/otg.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/otg.h`
- Purpose: higher-level OTG abstraction shared between host, gadget, and PHY/controller code.
- Important symbols: `struct usb_otg`, `struct usb_otg_caps`, inline wrappers `otg_start_hnp()`, `otg_set_vbus()`, `otg_set_host()`, `otg_set_peripheral()`, `otg_start_srp()`, and `enum usb_dr_mode`.
- Dependencies/integration: links generic PHY (`struct phy`/`usb_phy`), host bus, and gadget objects; exports role-mode queries like `usb_get_dr_mode()`.
- Risks/study notes: wrappers return `-ENOTSUPP` when callbacks are absent, so callers must distinguish unsupported from runtime failure; this header is policy-light and mostly declarative.
