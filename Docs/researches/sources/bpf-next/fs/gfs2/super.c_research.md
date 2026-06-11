# Research: sources/bpf-next/fs/gfs2/super.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/super.c`
- Purpose: GFS2 superblock lifecycle and VFS integration: journal index teardown, statfs aggregation/sync, freeze/thaw, inode writeback/dirty handling, inode eviction/delete, unmount, and `super_operations`.
- Important symbols/config: `gfs2_make_fs_rw()/gfs2_make_fs_ro()`, `gfs2_statfs_*`, `gfs2_lock_fs_check_clean()`, `gfs2_write_inode()`, `gfs2_dirty_inode()`, freeze helpers, `gfs2_drop_inode()`, eviction decision flow (`evict_should_delete`, `gfs2_upgrade_iopen_glock`, `evict_unlinked_inode`, `evict_linked_inode`, `gfs2_evict_inode`), and `gfs2_super_ops`.
- Dependencies/integration/risk/study notes: bridges VFS to GFS2 glocks, log, quota, recovery, rgrp, and xattr paths; highest-risk areas are freeze/recovery ordering, memory-pressure delete deferral, and remote-unlink/iopen coordination; study it by following the three eviction cases and the RO/RW transition paths.
