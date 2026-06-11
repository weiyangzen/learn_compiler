# Research: sources/bpf-next/fs/btrfs/extent_map.h

Source group: `group-003535-9c4a2ae0abae`
Grouped report: `Docs/researches/groups/group-003535-9c4a2ae0abae_research.md`

## `sources/bpf-next/fs/btrfs/extent_map.h`
- Purpose: Defines the in-memory extent map object, extent-map tree container, flag model, and the public cache-management API.
- Important symbols/configuration: Sentinel disk addresses `EXTENT_MAP_HOLE`, `EXTENT_MAP_INLINE`, and `EXTENT_MAP_LAST_BYTE` distinguish holes/inline from regular extents. `EXTENT_FLAG_*` bits track pinned, per-algorithm compression, prealloc, logging, and merged status.
- Data model: `struct extent_map` stores logical file range, full backing disk extent, decompression-relative offset/size, generation, flags, refcount, and a list node for the inode’s modified-extents tracking. Comments explicitly warn that merged maps no longer match a single on-disk file extent item.
- Inline helpers: `btrfs_extent_map_set_compression()`, `btrfs_extent_map_compression()`, and `btrfs_extent_map_is_compressed()` encode compression state. `btrfs_extent_map_block_start()` abstracts the physical start difference between compressed and uncompressed extents. `btrfs_extent_map_end()` is overflow-safe.
- API surface: Exposes tree init, lookup/search, add/remove/replace/drop/split operations, unpin/logging clear, shrinker hooks, and allocation/free.
- Dependencies: Minimal wrapper over Linux RB-tree/list/refcount plus Btrfs `fs.h` and compression enum definitions.
- Integration role: This header is the canonical description of what an extent map means for all call sites in I/O, fiemap, ordered-extents, and memory reclaim.
- Risks: Several fields have “whole on-disk extent” semantics (`disk_num_bytes`, `ram_bytes`, `offset`) that differ from logical `start/len`; confusing them will break compressed/prealloc behavior. The merged flag is runtime-only and must not be treated as on-disk metadata.
- Study notes: Understand the distinction between logical range, disk extent, and decompressed range before reading `extent_map.c` or `extent_io.c` users.
