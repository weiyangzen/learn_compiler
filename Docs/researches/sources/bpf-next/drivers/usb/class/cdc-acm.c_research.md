# Research: sources/bpf-next/drivers/usb/class/cdc-acm.c

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/class/cdc-acm.c`
Purpose: USB CDC ACM serial/modem driver bridging USB ACM interfaces to the Linux TTY layer as `ttyACM*`.

Important symbols/configuration:
- Minor management: `acm_minors`, `acm_get_by_minor`, `acm_alloc_minor`, `acm_release_minor`.
- Control requests: `acm_ctrl_msg`, `acm_set_control`, `acm_set_line`, `acm_send_break`.
- URB lifecycle: `acm_ctrl_irq`, `acm_read_bulk_callback`, `acm_write_bulk`, `acm_submit_read_urb(s)`, `acm_poison_urbs`.
- TTY integration: `acm_port_ops`, `acm_ops`, `acm_tty_*`, `acm_port_activate/shutdown`.
- Probe/disconnect/PM: `acm_probe`, `acm_disconnect`, `acm_suspend/resume/reset_resume`.
- Quirk/device matching table `acm_ids` is extensive and operationally important.
- New quirk bits are defined inside `acm_ctrl_msg`: `VENDOR_CLASS_DATA_IFACE`, `ALWAYS_POLL_CTRL`.

Dependencies/integration:
- Depends on `cdc-acm.h`, USB CDC descriptors, TTY core, PM/autosuspend, sysfs attributes, and USB class driver registration.
- Claims both control and data interfaces when they are separate.
- Exposes sysfs attributes for ACM capabilities and country-code descriptors when present.

Risks:
- Complex probe logic for malformed descriptors, combined interfaces, vendor-class data interfaces, and device-specific quirks.
- Notification reassembly (`notification_buffer`, `nb_index`) handles fragmented interrupt data; buffer growth and state resets matter.
- Resume/suspend path coordinates delayed writes, ctrl polling, and read URBs; ordering bugs can wedge the device.
- Quirk flags materially change semantics, especially `ALWAYS_POLL_CTRL` and interface-matching assumptions.

Study notes:
- The core architecture is: USB control/data URBs + `tty_port` wrapper + large quirk table.
- Write path is bounded by `ACM_NW` preallocated write buffers; reads use multiple URBs and throttle/unthrottle semantics.
- This file recently carries a targeted Lenovo/INGENIC quirk with persistent control polling, indicating active accommodation of odd composite devices.
