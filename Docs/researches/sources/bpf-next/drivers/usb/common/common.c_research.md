# Research: sources/bpf-next/drivers/usb/common/common.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/common/common.c`
- Purpose: shared helper library for host and gadget sides: stringification helpers, DT/firmware property parsing, OTG capability parsing, companion lookup, and common init/exit hooks.
- Important symbols: exported helpers such as `usb_ep_type_string`, `usb_otg_state_string`, `usb_speed_string`, `usb_get_maximum_speed`, `usb_get_maximum_ssp_rate`, `usb_state_string`, `usb_get_dr_mode`, `usb_get_role_switch_default_mode`, `usb_decode_interval`, plus OF-only helpers like `of_usb_get_dr_mode_by_phy` and `of_usb_update_otg_caps`. Globals `usb_debug_root` and `usb_dynids_lock` are also exported.
- Dependencies/config: uses firmware/device-property APIs, OF helpers under `CONFIG_OF`, debugfs, OTG enums/structs, and optional LED trigger init/exit via `common.h`.
- Integration role: central utility layer consumed by USB core, controller drivers, and gadget/OTG code; `subsys_initcall` creates `/sys/kernel/debug/usb` root and initializes USB LED triggers.
- Risks: `usb_get_maximum_speed()` treats SSP strings specially and returns `USB_SPEED_SUPER_PLUS` for matches after `device_property_match_property_string`; OF traversal in `of_usb_get_dr_mode_by_phy()` is subtle and easy to break with node/refcount mistakes.
- Study notes: this file mostly defines exported policy helpers, not active data paths; the interval decoding and DT/firmware parsing helpers are the most behaviorally significant pieces.
