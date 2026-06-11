# Research: sources/bpf-next/drivers/vfio/mdev/mdev_private.h

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/mdev/mdev_private.h`
- Purpose: shared internal declarations for the mediated device core.
- Important symbols/config: `mdev_bus_type`, `mdev_device_groups`, `to_mdev_type_attr`, `to_mdev_type`, and prototypes for parent/device sysfs helpers and create/remove functions.
- Dependencies/integration: included across all mdev source files.
- Risks: none directly; macro helpers are foundational for the custom kobject/sysfs plumbing.
- Study notes: concise header; mainly useful for understanding the split between type-level kobjects and device-level `struct device`.
