# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_dr.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_dr.c`
- Purpose: dual-role switching logic between host and gadget modes, including extcon, USB role switch, debugfs-triggered manual switching, and VBUS control.
- Important symbols: `ssusb_mode_sw_work` performs actual role transitions; `ssusb_set_mode` queues work; `ssusb_set_force_mode` manipulates IDDIG override bits; `ssusb_extcon_register` and `ssusb_role_sw_register` bind external role-control sources.
- Dependencies/integration: coordinates host and gadget halves via `ssusb_host_*`, `mtu3_start/stop`, `ssusb_set_vbus`, runtime PM, extcon, and USB role-switch framework.
- Risks/study notes: transitions are asynchronous and serialized through a work item; port 0 is special-cased as the only DRD-capable port; default-role handling differs between extcon, role-switch, and manual modes; forcing mode toggles low-level U2 control bits directly.
