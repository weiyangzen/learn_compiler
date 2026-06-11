# Research: sources/bpf-next/fs/btrfs/free-space-cache.h

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/free-space-cache.h`
- Purpose: public declarations and core in-memory data structures for free-space cache v1 and allocator-facing operations.
- Important symbols/config: `enum btrfs_trim_state`; `struct btrfs_free_space` (offset/bytes, optional bitmap, cached `max_extent_size`, trim state, bitmap extent count); `struct btrfs_free_space_ctl` (RB trees, thresholds, discardable stats, mutex/list state); `struct btrfs_io_ctl` for cache inode page I/O; helper inlines `btrfs_free_space_trimmed`, `btrfs_free_space_trimming_bitmap`, `btrfs_trim_interrupted`.
- Dependencies/integration: depends on `fs.h` for core Btrfs structs and on Linux RB-tree/list/locking primitives. Exposes allocator, cache load/write, cluster, discard/trim, and test hooks used from the rest of Btrfs.
- Risks/study notes: the header shows the core contract that `free_space_offset` and `free_space_bytes` must stay consistent, and that discardability accounting is incremental rather than recomputed. `btrfs_trim_interrupted()` explains why many trim loops are restartable.
