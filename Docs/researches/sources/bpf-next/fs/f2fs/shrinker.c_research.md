# Research: sources/bpf-next/fs/f2fs/shrinker.c

Source group: `group-003581-3a5fb2fadf07`
Grouped report: `Docs/researches/groups/group-003581-3a5fb2fadf07_research.md`

## `sources/bpf-next/fs/f2fs/shrinker.c`
- **Purpose:** Global shrinker integration for mounted F2FS instances. It reports reclaimable cache pressure and frees F2FS-specific caches under VM memory pressure; it also has a separate “donate files” cache-reclaim path.
- **Important symbols/configuration:** Global mount list `f2fs_list` protected by `f2fs_list_lock`; counting helpers `__count_nat_entries()`, `__count_free_nids()`, `__count_extent_cache()`; shrinker entry points `f2fs_shrink_count()` and `f2fs_shrink_scan()`; donation helpers `f2fs_donate_files()`, `do_reclaim_caches()`, `f2fs_reclaim_caches()`; lifecycle hooks `f2fs_join_shrinker()` / `f2fs_leave_shrinker()`. `shrinker_run_no` prevents revisiting the same superblock in one scan cycle.
- **Dependencies:** Uses F2FS node manager state (`NM_I(sbi)` NAT/free-nid counters), extent cache shrinkers (`f2fs_shrink_*_extent_tree()`), and NAT/NID reclaim functions. Synchronizes with unmount via `sbi->umount_mutex`, plus inode donation lists and page-cache invalidation for reclaim.
- **Integration role:** Connects per-filesystem caches to the kernel shrinker framework and provides system-wide cache pressure relief across all mounted F2FS instances. The donation path specifically reclaims page cache from inodes marked for donation.
- **Risks:** Global list walking mixes spinlocks with `mutex_trylock`, so ordering is deliberate. Reclaim is best-effort and can skip busy mounts. Donation reclaim invalidates page cache ranges under inode lock; behavior depends on inode flags and list integrity elsewhere.
- **Study notes:** This file is much simpler than `segment.c`: the main thing to learn is which caches F2FS considers reclaimable and how global iteration avoids deadlocking with unmount.
