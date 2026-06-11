# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_debugfs.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_debugfs.c`
- Purpose: debugfs exposure for MTU3 registers, endpoint state, QMU descriptors, probe registers, and manual dual-role controls.
- Important symbols: register tables (`mtu3_ippc_regs`, `mtu3_dev_regs`, `mtu3_csr_regs`, `mtu3_prb_regs`), show helpers like `mtu3_ep_used_show`, file-ops for endpoint/probe files, and dual-role write handlers `ssusb_mode_write`/`ssusb_vbus_write`.
- Dependencies/integration: attaches under a per-device debugfs root created in `mtu3_plat.c`; calls into `ssusb_mode_switch` and `ssusb_set_vbus`; uses `debugfs_create_file_aux` to pair display logic with metadata.
- Risks/study notes: several files are writable and directly poke controller registers or switch roles/VBUS, so they are powerful debugging interfaces; many show paths read controller state under `mtu->lock`, but writes rely on caller discipline and hardware tolerance.
