# Research: sources/bpf-next/drivers/usb/typec/class.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/class.c`
- Purpose: the main USB Type-C class implementation. It registers ports/partners/cables/plugs/altmodes as devices, exposes sysfs state, tracks roles/orientation/power mode, and wires partner and altmode relationships.
- Important symbols/configuration: `typec_register_port()`, `typec_register_partner()`, `typec_register_cable()`, `typec_*_register_altmode()` are the core constructors. Public update entry points include `typec_set_data_role()`, `typec_set_pwr_role()`, `typec_set_vconn_role()`, `typec_set_pwr_opmode()`, `typec_set_orientation()`, and `typec_partner_set_identity()`. `typec_port_register_altmodes()` auto-creates port altmodes from an `altmodes` child fwnode list with `svid`/`vdo`.
- Dependencies/integration: depends on the bus layer, mux/retimer classes, USB PD helpers, sysfs, uevents, and firmware property parsing. Port creation immediately acquires switch/mux/retimer handles and links optional USB PD objects.
- Risks: a large amount of behavior is policy-heavy and sysfs-driven; driver callbacks must obey locking and state sequencing. Altmode partner linkage relies on device enumeration and SVID matching, so ordering matters. `typec_unregister_partner()` clears `port->usb2_dev`/`usb3_dev`, which matters if other code assumes those references survive detach.
- Study notes: the file is the control plane of the subsystem. For bring-up, trace `typec_register_port()` first, then the partner/altmode registration helpers, then the exported `typec_set_*` reporters that low-level drivers call.
