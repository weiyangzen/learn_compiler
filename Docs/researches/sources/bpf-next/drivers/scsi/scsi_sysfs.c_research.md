# Research: sources/bpf-next/drivers/scsi/scsi_sysfs.c

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_sysfs.c`
- Purpose: implements the SCSI bus, class, device lifecycle, and host/device sysfs attributes.
- Important symbols: `scsi_bus_type`, `sdev_class`, `scsi_sysfs_register/unregister()`, `scsi_sysfs_add_sdev()`, `__scsi_remove_device()`, `scsi_remove_target()`, `__scsi_register_driver()`, `scsi_sysfs_device_initialize()`, and the large attribute tables for hosts and devices.
- Dependencies: core driver model (`bus_register`, `device_add`, `class_register`), runtime PM, block layer, transport helpers, device handler hooks, BSG registration, VPD storage, and scan/PM helpers from sibling files.
- Integration role: this is the publication and teardown layer. `scsi_scan.c` discovers/configures objects; this file makes them visible to the driver core and userspace, exposes control knobs like `scan`, `state`, `delete`, `timeout`, `queue_depth`, VPD/inquiry binary attrs, and handles device/target removal semantics.
- Risks: teardown is complex and non-reentrant, with explicit state transitions (`SDEV_CANCEL`, `SDEV_DEL`), queue destruction, work cancellation, and target reaping. Attribute visibility is dynamic and depends on callbacks and cached VPD pages, so ordering bugs here would be expensive.
- Study notes: the key lifetime boundary is `scsi_sysfs_device_initialize()` versus `scsi_sysfs_add_sdev()`: the former creates and links objects internally, the latter publishes them.
