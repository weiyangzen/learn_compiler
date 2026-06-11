# Research: sources/bpf-next/fs/super.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/super.c`
- Purpose: core VFS superblock lifecycle file. It allocates, publishes, shares, locks, freezes, remounts, iterates, and destroys `struct super_block`, and provides generic helpers used by filesystem `get_tree()` / `kill_sb()` paths.
- Important symbols: `super_lock()/super_wake()` gate mount/shutdown visibility with `SB_BORN`, `SB_DYING`, `SB_DEAD`; `alloc_super()` initializes shrinker/LRUs/lock classes; `sget_fc()/sget()/sget_dev()` implement superblock lookup-or-create; `generic_shutdown_super()` performs fs-independent teardown; `freeze_super()/thaw_super()` implement multi-holder freeze state machine; `setup_bdev_super()/get_tree_bdev_flags()` wire block-backed mounts.
- Dependencies: heavy VFS integration with `fs_context`, `file_system_type`, block layer (`bdev_*`, `blk_holder_ops`), shrinkers, list_lru, security hooks, fsnotify, fscrypt, writeback, user namespaces, and per-cpu rwsems for freeze levels.
- Integration role: this is the common substrate every filesystem uses for mount sharing, active/temp refs (`s_active`, `s_count`), emergency remount/thaw, anonymous device allocation, and per-super cache reclaim.
- Risks: correctness is dominated by lock/refcount ordering. Subtle races exist around `sb_lock`, `s_umount`, publication before `SB_BORN`, waiting on `SB_DEAD`, and freeze nesting/ownership (`FREEZE_EXCL`, `freeze_owner`). `super_cache_count()` intentionally runs partially lockless and relies on mount-time barriers.
- Study notes: trace the lifecycle `alloc_super -> sget_fc -> fill_super -> vfs_get_tree -> super_wake(SB_BORN) -> deactivate/generic_shutdown_super -> kill_super_notify -> put_super`. Also map the freeze state transitions `SB_UNFROZEN -> WRITE -> PAGEFAULT -> FS -> COMPLETE`.
