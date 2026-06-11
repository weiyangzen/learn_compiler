# Research: sources/bpf-next/fs/hfs/super.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/super.c`
- Purpose: HFS filesystem registration, mount/reconfigure logic, superblock ops, mount-option parsing, and delayed MDB writeback scheduling.
- Important symbols: `hfs_fill_super()` initializes `hfs_sb_info`, loads MDB/B-trees, and resolves the root inode; `hfs_mark_mdb_dirty()` queues delayed commit work; `hfs_sync_fs()`, `hfs_put_super()`, and `hfs_reconfigure()` handle persistence and remount policy; `hfs_param_spec`/`hfs_parse_param()` define supported mount options.
- Dependencies/integration: glues together `mdb.c`, `inode.c`, catalog lookup, NLS loading, and VFS registration. It also owns the inode slab cache lifecycle.
- Risks/study notes: remount-to-rw is gated by clean-unmount and volume-lock bits only. Delayed MDB flushes rely on `work_queued` under `work_lock`; debugging metadata persistence requires tracking both this workqueue path and explicit sync/fsync paths.
