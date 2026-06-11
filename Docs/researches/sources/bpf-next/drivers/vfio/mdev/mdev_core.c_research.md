# Research: sources/bpf-next/drivers/vfio/mdev/mdev_core.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/mdev/mdev_core.c`
- Purpose: core lifecycle for mediated device parents and mdev instances, including parent registration, device create/remove, and global mdev list tracking.
- Important symbols/config: `mdev_register_parent()/mdev_unregister_parent()`, `mdev_device_create()/mdev_device_remove()`, `mdev_device_release()`, parent `unreg_sem`, global `mdev_list`.
- Dependencies/integration: works with sysfs helpers from `mdev_sysfs.c` and bus driver plumbing from `mdev_driver.c`; mdev instances are ordinary devices on `mdev_bus_type`.
- Risks: create/remove races with parent unregister are controlled by `unreg_sem`; available instance accounting depends on whether the driver provides `get_available`; duplicate UUID detection is global across all parents.
- Study notes: `mdev_device_create()` is the key path behind the sysfs `create` attribute and shows the order: allocate device, set name, block against unregister, `device_add`, explicit driver attach, then sysfs links.
