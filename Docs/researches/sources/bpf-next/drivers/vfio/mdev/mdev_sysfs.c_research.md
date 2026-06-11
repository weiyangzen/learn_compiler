# Research: sources/bpf-next/drivers/vfio/mdev/mdev_sysfs.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/mdev/mdev_sysfs.c`
- Purpose: implements sysfs for mediated device types and instances, including `create`, `remove`, type attributes, and type/device symlink wiring.
- Important symbols/config: custom `struct mdev_type_attribute`; type attrs `create`, `device_api`, `name`, `available_instances`, optional `description`; per-device `remove`; `mdev_type_add/remove()` and `parent_create/remove_sysfs_files()`.
- Dependencies/integration: `create_store()` calls `mdev_device_create()`, `remove_store()` calls `mdev_device_remove()`. Type kobjects live under a parent’s `mdev_supported_types` kset.
- Risks: UUID parsing is strict; `remove_store()` uses `device_remove_file_self()` before deleting the device; type descriptions are conditional on `show_description`.
- Study notes: this file defines most of the user-facing mediated-device admin ABI, especially the sysfs topology and create/remove semantics.
