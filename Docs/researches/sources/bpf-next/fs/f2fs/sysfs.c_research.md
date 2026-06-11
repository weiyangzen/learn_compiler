# Research: sources/bpf-next/fs/f2fs/sysfs.c

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/f2fs/sysfs.c`
Purpose: defines F2FS runtime observability and tuning interfaces under sysfs and procfs. It maps in-memory fields and computed stats to per-mount kobjects and creates debug-style proc views for segment/discard/donation state.

Important symbols/configuration:
- `struct f2fs_attr` and `struct f2fs_base_attr`: generic attribute descriptors with custom show/store callbacks plus offset-based field access.
- `__struct_ptr()`, `f2fs_sbi_show()`, `__sbi_store()`: central dispatch for reading/writing fields across `f2fs_sb_info`, GC thread, segment manager, discard control, NM, ATGC, checkpoint control, and fault injection state.
- Attribute macros (`F2FS_RW_ATTR`, `F2FS_GENERAL_RO_ATTR`, etc.) generate the large sysfs surface.
- Kconfig-gated surfaces: `CONFIG_F2FS_STAT_FS`, `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_IOSTAT`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_FS_ENCRYPTION`.
- `f2fs_register_sysfs()/f2fs_unregister_sysfs()` and `f2fs_init_sysfs()/f2fs_exit_sysfs()` create global `/sys/fs/f2fs/{features,tuning}` plus per-superblock sysfs/proc trees.

Dependencies/integration role:
- Reads and mutates live state owned by `super.c`, segment manager, GC, discard, checkpoint, iostat, and fault injection code.
- Depends on `f2fs_commit_super()` for persistent updates to extension lists.
- Proc views (`segment_info`, `victim_bits`, `disk_map`, `inject_stats`, etc.) are inspection tools for operators and developers.

Risks:
- Store paths are mostly string-name special cases; adding new attributes without consistent validation/locking is easy to get wrong.
- Some writes affect live background threads and scheduling (`gc_urgent`, checkpoint ioprio, task nice values), so races and policy regressions matter.
- Offset-based generic access is compact but type-fragile; wrong `size` or `offset` would silently corrupt runtime state.
- Sysfs ABI is broad and partially deprecated (`features` vs `feature_list`); compatibility expectations matter.

Study notes:
- Read `__sbi_store()` first; it contains most policy/validation logic.
- Separate the four exposed surfaces: per-mount attributes, global kernel-supported features, per-mount on-disk feature list, and procfs debug dumps.
- The file is primarily control-plane glue, not core filesystem logic.
