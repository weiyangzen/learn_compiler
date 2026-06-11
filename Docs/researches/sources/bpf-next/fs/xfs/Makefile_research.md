# Research: sources/bpf-next/fs/xfs/Makefile

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/Makefile`
- Purpose: defines the composition of the `xfs` object and maps Kconfig symbols to concrete compilation units.
- Important structure: `xfs-y` is layered into trace support, `libxfs/` core logic, high-level VFS glue, transaction/log recovery code, and optional feature buckets. `CONFIG_XFS_RT`, `CONFIG_XFS_QUOTA`, `CONFIG_XFS_POSIX_ACL`, `CONFIG_XFS_ONLINE_SCRUB`, and `CONFIG_XFS_ONLINE_REPAIR` each append targeted source sets.
- Dependencies: uses `ccflags-y` include paths for trace events and `libxfs`; conditionally adds modules based on unrelated global config like `CONFIG_SYSCTL`, `CONFIG_COMPAT`, `CONFIG_MEMORY_FAILURE`, `CONFIG_FS_DAX`, and `CONFIG_EXPORTFS_BLOCK_OPS`.
- Integration role: this is the build map that ties the allocation-group code in `libxfs/` to higher-level XFS runtime pieces such as scrub, quota, sysfs, ioctl compat, and pNFS.
- Risks: ordering matters for trace-heavy files (`xfs_trace.o`, scrub `trace.o`); a missing config symbol can silently omit major functionality; code readers should not assume every referenced subsystem is always compiled.
- Study notes: for this work item, it shows that `xfs_ag*`, `xfs_alloc*`, and `xfs_alloc_btree*` live in the reusable `libxfs` layer and are always part of `CONFIG_XFS_FS`.
