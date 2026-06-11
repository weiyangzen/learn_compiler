# Research: sources/bpf-next/drivers/md/dm-cache-metadata.c

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-metadata.c`
- Purpose: persistent metadata engine for DM cache. It manages the on-disk superblock, transaction lifecycle, mappings, dirty/discard state, policy hints, stats, shared-open semantics, and recovery/abort.
- Important symbols/configuration: `struct cache_disk_superblock`; metadata versions `MIN_CACHE_VERSION` 1 and `MAX_CACHE_VERSION` 2; flag bits `CLEAN_SHUTDOWN` and `NEEDS_CHECK`; mapping bits `M_VALID`/`M_DIRTY`; `struct dm_cache_metadata`; `pack_value()` / `unpack_value()` encode mapping entries as `(oblock << 16) | flags`.
- Dependencies: persistent-data stack (`dm-array`, `dm-bitset`, `dm-space-map`, `dm-transaction-manager`, `dm-block-manager`), block device APIs, refcounting, and policy helpers for hint compatibility.
- Integration role: this is the durable state backend for the cache target. It formats or opens metadata, exposes mutation/read APIs from the header, and keeps a per-`bdev` refcounted singleton so target reloads do not open duplicate metadata/bufio stacks.
- Risks: error paths and transaction boundaries are complex. Version 1 stores dirty state in mapping flags; version 2 stores it in a separate bitset, so callers must respect format differences. Hint reuse is intentionally conservative: only on clean shutdown and matching policy identity. If abort recovery fails, `fail_io` permanently disables most further operations. Visible error-path concern: in `__load_mappings()`, failure from `dm_bitset_cursor_begin()` calls `dm_array_cursor_end(&cmd->hint_cursor)` even when `hints_valid` was false and that cursor was never begun.
- Study notes: commit flow is `dm_tm_pre_commit()` -> copy space-map root -> lock/update superblock -> `dm_tm_commit()`. `dm_cache_metadata_abort()` deliberately recreates the block manager outside `root_lock` to avoid shrinker-related ABBA deadlock.
