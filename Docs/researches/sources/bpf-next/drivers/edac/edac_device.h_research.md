# Research: sources/bpf-next/drivers/edac/edac_device.h

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/edac_device.h`
- Purpose and integration: public definitions for the generic `edac_device` subsystem, separate from memory-controller EDAC; it defines the hierarchy model, counters, sysfs attribute hooks, control structure, and exported APIs.
- Important symbols and dependencies: `struct edac_device_ctl_info`, `struct edac_device_instance`, `struct edac_device_block`, controller/block sysfs attribute wrapper types, allocation/add/del function declarations, and inline CE/UE wrappers; hierarchy is explicitly two-level beneath the device (`instance` then `block`). Depends on core kernel object, sysfs, workqueue, and `<linux/edac.h>`.
- Risks and study notes: this is a legacy interface with explicit instance/block topology and manual sysfs extension points, so low-level drivers must keep numbering and lifetime rules consistent; `__edac_device_free_ctl_info()` assumes ownership of `pvt_info`, `blocks`, and `instances`, matching the allocator in `edac_device.c`.
