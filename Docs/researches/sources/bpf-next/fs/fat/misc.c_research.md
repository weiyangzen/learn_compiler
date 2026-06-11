# Research: sources/bpf-next/fs/fat/misc.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/misc.c`
- Purpose: shared FAT misc helpers for error policy, FSINFO flushing, cluster-chain extension, timestamp conversion/truncation, and multi-buffer sync.
- Important symbols: `__fat_fs_error()` enforces `errors=` mount policy; `_fat_msg()` formats messages; `fat_clusters_flush()` writes FAT32 FSINFO counters; `fat_chain_add()` appends new clusters to an inode’s chain; `fat_time_fat2unix()`, `fat_time_unix2fat()`, `fat_truncate_atime()`, `fat_truncate_time()`, `fat_update_time()` encode FAT timestamp rules; `fat_sync_bhs()` flushes buffer-head arrays.
- Dependencies: uses mount options from `msdos_sb_info`, FAT entry access for chain extension, and VFS inode timestamp setters. Exported time helpers are exercised by `fat_test.c`.
- Integration role: this file provides cross-cutting primitives consumed throughout the subsystem: allocation and directory creation call `fat_chain_add()`, inode/file paths call time helpers, and mount/unmount or writeback can flush FSINFO.
- Risks: FAT timestamp handling is lossy by design: 2-second mtime granularity and day-granularity atime; `fat_chain_add()` warns and invalidates cache if computed cluster count and `i_blocks` diverge, signaling latent metadata inconsistency.
- Study notes: the timezone logic is inverted through `fat_tz_offset()` and worth reading slowly. FAT stores local times, so conversion must apply configured `time_offset` or `sys_tz`.
