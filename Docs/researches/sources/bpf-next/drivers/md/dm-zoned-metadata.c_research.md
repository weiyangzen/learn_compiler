# Research: sources/bpf-next/drivers/md/dm-zoned-metadata.c

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm-zoned-metadata.c`
- Purpose: on-disk/in-memory metadata engine for the `dm-zoned` target. It owns superblock parsing/validation, metadata block caching, chunk-to-zone mapping, per-zone valid-block bitmaps, free/mapped zone lists, and metadata flushing/recovery.
- Important symbols/configuration:
  - On-disk format:
    - `DMZ_META_VER = 2`, `DMZ_MAGIC`, `struct dmz_super`, `struct dmz_map`.
    - Layout is explicitly documented: superblock, mapping table, then bitmap blocks stored in conventional/randomly writable metadata zones.
  - Core in-memory state:
    - `struct dmz_metadata` tracks geometry, counts, xarray of `dm_zone`, metadata cache state, map cache, reserved sequential zones, and synchronization primitives.
    - `struct dmz_mblock` is the cached metadata-block descriptor with RB-tree lookup, LRU/dirty lists, page backing, and I/O state flags.
  - Metadata cache/I/O:
    - `dmz_alloc_mblock()`, `dmz_get_mblock[_fast/_slow]()`, `dmz_release_mblock()`, `dmz_dirty_mblock()`, `dmz_write_mblock()`, shrinker callbacks.
    - `dmz_mblock_bio_end_io()` drives async read/write completion and bit-wakeup synchronization.
  - Superblock handling:
    - `dmz_check_sb()` validates magic, version, CRC, position, UUID/label consistency, metadata sizing, reserved sequential zones, and chunk counts.
    - `dmz_load_sb()` chooses the highest-generation valid superblock set and recovers invalid sets by copying metadata from the other set.
  - Zone discovery/init:
    - `dmz_init_zones()`, `dmz_init_zone()`, `dmz_emulate_zones()` populate `dm_zone` descriptors and identify metadata/superblock zones.
  - Mapping and allocation:
    - `dmz_load_mapping()` reconstructs mapped/unmapped/random/sequential/cache/reserved lists from on-disk tables.
    - `dmz_get_chunk_mapping()`, `dmz_put_chunk_mapping()`, `dmz_get_chunk_buffer()`, `dmz_alloc_zone()`, `dmz_free_zone()`, `dmz_map_zone()`, `dmz_unmap_zone()`.
  - Valid-block tracking:
    - `dmz_get_bitmap()`, `dmz_validate_blocks()`, `dmz_invalidate_blocks()`, `dmz_block_valid()`, `dmz_first_valid_block()`, `dmz_copy_valid_blocks()`, `dmz_merge_valid_blocks()`, `dmz_get_zone_weight()`.
  - Flush path:
    - `dmz_flush_metadata()` logs dirty metadata to the secondary set first, updates its superblock, then writes primary in place and commits via primary superblock generation bump.
- Dependencies/configuration:
  - Uses `dm-zoned.h`, block BIO APIs, CRC32, UUID helpers, xarray, shrinker infrastructure, RB trees, zone-report APIs, and many zone-state helpers/macros from the header.
  - Assumes 4 KiB metadata blocks (`DMZ_BLOCK_SIZE`) and per-zone bitmap packing derived from zone geometry.
- Integration role:
  - This file is the authoritative persistence layer for `dm-zoned-target.c` and `dm-zoned-reclaim.c`.
  - It converts raw device zone reports plus superblock data into runtime allocators/lists and the chunk mapping used for all I/O routing.
- Risks:
  - Many invariants depend on accurate zone geometry and matching metadata copies; corruption can cascade into bad mapping/list state.
  - Cache refcounting and dirty/LRU transitions are subtle; misuse could leak mblocks or free blocks still referenced.
  - Recovery tolerates some superblock damage but only within the visible two-set plus tertiary-check model.
  - Zone write error repair (`dmz_handle_seq_write_err()`) depends on refreshed device state and may invalidate blocks if write pointer regressed.
- Study notes:
  - Best reading order: superblock structures, `dmz_ctr_metadata()`, `dmz_init_zones()`, `dmz_load_sb()`, `dmz_load_mapping()`, then the bitmap helpers.
  - The two-copy metadata update protocol is effectively a small log/commit scheme keyed by `sb_gen`.
