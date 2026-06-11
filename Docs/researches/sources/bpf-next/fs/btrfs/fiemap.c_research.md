# Research: sources/bpf-next/fs/btrfs/fiemap.c

Source group: `group-003535-9c4a2ae0abae`
Grouped report: `Docs/researches/groups/group-003535-9c4a2ae0abae_research.md`

## `sources/bpf-next/fs/btrfs/fiemap.c`
- Purpose: Btrfs implementation of `fiemap`, combining subvolume-tree file extent items with delalloc/ordered-extent awareness to report logical-to-physical mappings accurately.
- Important symbols/configuration: `struct fiemap_cache` buffers ready extents and caches one merge candidate to avoid immediate emission, reduce fragmentation, and prevent deadlocks if the userspace fiemap buffer is mmap’d to the same file. `BTRFS_FIEMAP_FLUSH_CACHE` is a private restart signal used when the intermediate buffer fills.
- Search/walk logic: `fiemap_search_slot()` finds the first relevant extent item and clones the leaf into a private extent buffer so long operations do not hold the real leaf locked. `fiemap_next_leaf_item()` advances across leaves while preserving that clone strategy.
- Extent classification: `extent_fiemap()` walks file extent items and emits inline extents, regular extents, explicit holes, implicit holes (`NO_HOLES` case), and prealloc extents. `fiemap_process_hole()` inspects the inode io_tree for delalloc within hole/prealloc ranges and may emit a mix of `DELALLOC`, `UNKNOWN`, `UNWRITTEN`, and shared extents.
- Sync/last-extent handling: `btrfs_fiemap()` uses `fiemap_prep()` and, for `FIEMAP_FLAG_SYNC`, waits for ordered extents twice: once before taking the inode lock and once after, to close the race with new writes. `fiemap_find_last_extent_offset()` helps decide when to mark the final result with `FIEMAP_EXTENT_LAST`.
- Dependencies: Uses backref share checks, inode locking, path search helpers, file extent item accessors, io-tree delalloc search, and extent-buffer clone/copy helpers from `extent_io`.
- Integration role: This code is a consumer of both metadata (subvolume-tree file extent items) and runtime state (delalloc/ordered extents) to present a stable exported mapping view to userspace.
- Risks: Correctness relies on restart logic after unlocking/relocking ranges, especially when ordered extents complete and split/replace file extent items mid-scan. The buffered-emission design avoids deadlocks but adds overlap-trimming complexity. Shared-extent detection can be expensive and is interleaved with leaf walking.
- Study notes: Follow `btrfs_fiemap()` -> `extent_fiemap()` -> `emit_fiemap_extent()`/`fiemap_process_hole()`. The most important subtlety is why fiemap clones leaves and why it must sometimes unlock, flush cached output, and restart.
