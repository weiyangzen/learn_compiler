# Research: sources/bpf-next/drivers/xen/xenbus/xenbus_probe.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xenbus/xenbus_probe.c`
- Purpose: core Xenbus device-model implementation for matching, probing, removing, restoring, and enumerating Xen devices from Xenstore.
- Important symbols: exported globals `xen_store_evtchn`, `xen_store_interface`, `xen_store_domain_type`; device helpers `xenbus_match`, `xenbus_dev_probe/remove`, `xenbus_probe_node/devices`, `xenbus_dev_changed`, power hooks `xenbus_dev_freeze/restore/thaw`, xenstore notifier chain, initialization logic `xenbus_init`, `xenbus_probe_initcall`.
- Dependencies: Xen HVM/PV detection and params, Xenstore shared page/event channel setup, bus/device core, watch registration, proc/xen compatibility, notifier and initcall infrastructure.
- Integration role: this is the main Xenbus bootstrap and enumeration layer. It discovers whether xenstore is PV/HVM/local, maps the interface, starts comms, then later enumerates frontend/backend buses and reacts to Xenstore path changes.
- Device lifecycle: creates `struct xenbus_device` from store paths, probes via bus-specific drivers, tracks `otherend`, creates sysfs attributes, and force-cleans devices if Xenstore nodes vanish or backend identity resets.
- Risks: initialization is highly environment-dependent (`XS_PV`, `XS_HVM`, `XS_LOCAL`); delayed HVM callback/xenstore readiness is tricky; `dev->vanished` handling exists to recover from backend crashes/reset but makes state transitions nontrivial.
- Study notes: this file explains overall Xenbus startup order and is the anchor for understanding the frontend/backend probe files.
