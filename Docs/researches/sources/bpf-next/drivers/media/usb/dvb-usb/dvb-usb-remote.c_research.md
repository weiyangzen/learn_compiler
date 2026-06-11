# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-remote.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-remote.c`
- Purpose: generic remote-control support for DVB-USB devices, supporting both legacy input-device polling and rc-core based polling/bulk modes.
- Important symbols: legacy keymap helpers `legacy_dvb_usb_getkeycode/setkeycode`; polling work items `legacy_dvb_usb_read_remote_control` and `dvb_usb_read_remote_control`; init helpers `legacy_dvb_usb_remote_init`, `rc_core_dvb_usb_remote_init`; exported `dvb_usb_remote_init`, `dvb_usb_remote_exit`; exported NEC parser `dvb_usb_nec_rc_key_to_event`.
- Dependencies: input subsystem, rc-core, delayed work, per-device RC properties from device tables, USB path helper `usb_make_path`.
- Integration role: the library side of RC handling. Device drivers only provide maps/protocols/query callbacks; this file creates the input or rc-core device and schedules polling if needed.
- Risks: legacy setkeycode appears to assign `keymap->keycode = ke->keycode` instead of `keymap[index].keycode`, which looks like a likely bug; polling is skipped if disabled or if bulk mode is active; repeat handling differs between legacy and rc-core paths.
- Study notes: separate “legacy” and “core” mentally. Older drivers use raw keymaps and synthetic input events; newer ones mostly use rc-core with protocol/scancode reporting.
