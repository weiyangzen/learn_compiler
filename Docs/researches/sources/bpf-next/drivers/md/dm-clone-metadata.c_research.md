# Research: sources/bpf-next/drivers/md/dm-clone-metadata.c

Source group: `group-002077-ea39303db7b1`
Grouped report: `Docs/researches/groups/group-002077-ea39303db7b1_research.md`

## `sources/bpf-next/drivers/md/dm-clone-metadata.c`
Purpose: persistent metadata backend for `dm-clone`. It owns the on-disk superblock/bitset, keeps an in-core hydrated-region bitmap, and implements a two-phase commit so metadata only advances after destination-device data is durable.

Important symbols/configuration:
- `struct superblock_disk` stores checksum, magic/version, space-map root, `region_size`, `target_size`, and `bitset_root`.
- `struct dm_clone_metadata` holds block manager / space map / transaction manager, `region_map`, dual dirty maps (`dmap[2]`), locking (`rw_semaphore lock`, `bitmap_lock`), and mode flags `read_only`, `hydration_done`, `fail_io`.
- `struct dirty_map` tracks per-region dirty bits plus `dirty_words` to commit only changed bitset words.
- Superblock validation is via `sb_validator`; metadata version is currently fixed to `1`.
- Commit API is explicit: `dm_clone_metadata_pre_commit()` swaps active dirty maps, `dm_clone_metadata_commit()` flushes only the committing dirty map.

Dependencies:
- Persistent-data stack: `dm-bitset`, `dm-space-map`, `dm-block-manager`, `dm-transaction-manager`.
- Linux bitmap/bitops and block-device interfaces.

Integration role:
- `dm_clone_metadata_open()` opens or formats metadata, loads the on-disk bitset into `region_map`, initializes dirty maps, and sets `hydration_done` if fully hydrated.
- Runtime mutation is via `dm_clone_set_region_hydrated()` and `dm_clone_cond_set_range()`, both updating `region_map` and the current dirty map without blocking.
- Abort/recovery path destroys and reopens persistent-data structures (`dm_clone_metadata_abort()`), and optionally reloads the in-core bitset (`dm_clone_reload_in_core_bitset()`).
- Query helpers expose hydration state and metadata usage to the target.

Risks:
- `dm_clone_reload_in_core_bitset()` intentionally bypasses `bitmap_lock`; callers must enforce the documented sequencing.
- Dirty map swapping assumes the next map is clean; failed commits leave strong invariants (`WARN_ON(next_dmap->changed || cmd->committing_dmap)`).
- `dm_clone_metadata_close()` skips persistent-data teardown when `fail_io` is set, implying callers rely on partial-failure semantics rather than full cleanup.
- Hydration completion check uses `bitmap_full(region_map, nr_regions)` after commit; potentially expensive on very large targets.

Study notes:
- The central idea is crash consistency: region bits are not persisted until after clone data was flushed.
- `dirty_words` is the optimization worth remembering; it avoids scanning the whole region bitmap during commit.
- Separate “in-core truth for routing” from “on-disk committed truth for recovery”.
