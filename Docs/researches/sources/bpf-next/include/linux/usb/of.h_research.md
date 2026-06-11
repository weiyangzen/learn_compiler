# Research: sources/bpf-next/include/linux/usb/of.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/of.h`
- Purpose: Open Firmware / device-tree helper API for USB role, OTG caps, PHY mode, and per-port/interface node discovery.
- Important symbols: `of_usb_get_dr_mode_by_phy()`, `of_usb_host_tpl_support()`, `of_usb_update_otg_caps()`, `usb_of_get_*_node()`, `usb_of_has_combined_node()`, `of_usb_get_phy_mode()`.
- Dependencies/integration: bridges generic USB code with OF-described hardware topology; when `CONFIG_OF` or `CONFIG_USB_SUPPORT` is off, functions degrade to fixed unknown/false/NULL results.
- Risks/study notes: the stubbed fallbacks are safe for compilation but can mask missing firmware integration paths; several APIs return nodes/devices whose reference/lifetime rules are not visible here.
