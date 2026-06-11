# Research: sources/bpf-next/include/linux/sysfs.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/sysfs.h`
- Purpose: core kernel sysfs interface header defining text/binary attribute descriptors, attribute groups, helper macros, and the public create/remove/update APIs used by subsystems exposing kobjects to userspace.
- Important symbols: `struct attribute`, `struct attribute_group`, `struct bin_attribute`, `struct sysfs_ops`; visibility helpers `DEFINE_SYSFS_*_GROUP_VISIBLE`, `SYSFS_GROUP_VISIBLE`; attribute constructors like `__ATTR*`, `BIN_ATTR*`; permission validator `VERIFY_OCTAL_PERMISSIONS`.
- Configuration/dependencies: behavior splits hard on `CONFIG_SYSFS`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_CFI`; depends on `kernfs`, `kobject`/namespace types, lockdep, mode types, and atomic/kernel utility headers.
- Integration role: wraps kernfs-facing operations (`sysfs_create_*`, `sysfs_remove_*`, group/link ownership changes, notify helpers) so drivers and core objects can publish files, directories, links, and binary blobs with mostly static descriptors.
- Risks/study notes: many APIs become successful no-ops when `CONFIG_SYSFS=n`, which can hide missing error handling; dynamic attributes must use `sysfs_attr_init()`/`sysfs_bin_attr_init()` under lockdep builds; group visibility macros rely on exact callback naming conventions; permission macros reject unsafe/non-monotonic mode layouts at build time.
