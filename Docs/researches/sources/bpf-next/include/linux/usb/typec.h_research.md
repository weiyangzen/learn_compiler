# Research: sources/bpf-next/include/linux/usb/typec.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/typec.h`
Purpose: primary kernel-facing USB Type-C class API. Important symbols: enums for port/data/power/orientation/USB modes; descriptors (`typec_capability`, `typec_partner_desc`, `typec_cable_desc`, `typec_altmode_desc`); operations table `typec_operations`; registration/state APIs for ports, partners, cables, plugs, altmodes, and USB-PD metadata. Dependencies: generic device model, fwnode, USB Power Delivery types. Integration role: contract between Type-C controller drivers, altmode drivers, mux/retimer helpers, and sysfs/class plumbing. Risks: many callbacks are optional and role-dependent; bitfields/BCD revision fields are ABI-like and easy to misuse; typoed `deattach` callback is part of API surface and must be matched literally. Study notes: track lifecycle order (`register_port` -> partner/cable/plug -> altmodes), and distinguish port role (`typec_port_type`) from live power role (`typec_role`) and data role.
