# Research: sources/bpf-next/include/linux/configfs.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/configfs.h`
Purpose: public kernel-side API for defining configfs items/groups/subsystems, their attributes, and dependency management.

- Important symbols: `struct config_item`, `struct config_group`, `struct config_item_type`, `struct configfs_attribute`, `struct configfs_bin_attribute`, `struct configfs_item_operations`, `struct configfs_group_operations`, `struct configfs_subsystem`; attribute-definition macros `CONFIGFS_ATTR*` and `CONFIGFS_BIN_ATTR*`; registration and dependency APIs.
- Dependencies: uses VFS-ish types (`dentry`, `file`, `vm_area_struct`), lists, krefs, mutexes, modules.
- Integration role: configfs-backed kernel modules define object hierarchies and per-item attributes through this header’s type system and callbacks.
- Risks: comments highlight strict rules around reference counting, destructors, and when dependency APIs may sleep or may not be called from configfs callbacks. Misuse is easy and can deadlock or leak.
- Study notes: unlike sysfs, configfs models user-created kernel objects. `default_groups` and `make_item`/`make_group` are the core extensibility points.
