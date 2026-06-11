# Research: sources/bpf-next/fs/nilfs2/the_nilfs.c

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nilfs2/the_nilfs.c`
- Purpose: owns the shared per-device NILFS object lifecycle: allocation, superblock loading/validation, recovery setup, segment accounting, discard/free-space helpers, and mounted-checkpoint tree management.
- Important symbols/configuration: `alloc_nilfs()`, `destroy_nilfs()`, `init_nilfs()`, `load_nilfs()`, `nilfs_valid_sb()`, `nilfs_load_super_block()`, `nilfs_store_disk_layout()`, `nilfs_set_last_segment()`, `nilfs_find_or_create_root()`, `nilfs_put_root()`.
- Dependencies: block layer, CRC32, superblock readers, DAT/CPFILE/SUFILE loaders, sysfs creation, and NILFS recovery helpers from other NILFS units included here.
- Integration role: this is the mount-time control path. `init_nilfs()` establishes disk geometry and log cursor; `load_nilfs()` finds the latest super-root, creates sysfs, optionally runs roll-forward recovery, and leaves `the_nilfs` ready for normal operation.
- Risks: `nilfs_find_or_create_root()` inserts a new root into the rb-tree before calling `nilfs_sysfs_create_snapshot_group()`, but on sysfs creation failure it just `kfree(new)` without rb-tree removal, leaving a dangling tree node; `load_nilfs()` temporarily clears `SB_RDONLY` during recovery, so callers must tolerate transient writable state; discard coalescing in `nilfs_discard_segments()` is partial-progress by design if a later discard fails.
- Study notes: the two-superblock fallback logic is central. Trace `nilfs_load_super_block()` and `load_nilfs()` together to understand spare-superblock rollback, blocksize re-read, and recovery gating.
