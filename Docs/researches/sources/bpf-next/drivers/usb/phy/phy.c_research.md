# Research: sources/bpf-next/drivers/usb/phy/phy.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/phy/phy.c`
- Purpose: core legacy USB PHY registry plus charger/extcon integration, notifier fanout, uevent generation, and managed lookup helpers.
- Important symbols/config: global `phy_list` guarded by `phy_lock`; lookup/add/remove APIs (`usb_get_phy*`, `usb_add_phy*`, `usb_remove_phy()`); charger helpers (`usb_phy_set_charger_current()`, `usb_phy_set_charger_state()`, `usb_phy_get_charger_current()`); extcon hookup in `usb_add_extcon()`.
- Dependencies/integration: every legacy PHY driver registers here; consumers get PHYs by type, device node, or phandle; charger state is surfaced via notifier chains and `KOBJ_CHANGE` uevents with `USB_CHARGER_STATE` / `USB_CHARGER_TYPE`.
- Risks/study notes: `usb_add_phy_dev()` allows multiple PHYs without duplicate-type checks, unlike `usb_add_phy()`; charger signaling is asynchronous via workqueues; extcon behavior changes depending on whether driver supplied `vbus_nb` versus relying on charger-type notifiers.
