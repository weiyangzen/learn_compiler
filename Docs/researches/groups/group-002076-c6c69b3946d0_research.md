## `sources/bpf-next/drivers/md/dm-bufio.c`
- Purpose: device-mapper buffered I/O/cache layer for block-sized metadata-style access. It owns buffer allocation, cache lookup/eviction, read/write submission, dirty tracking, shrinker integration, and exported client APIs such as `dm_bufio_read()`, `dm_bufio_new()`, `dm_bufio_prefetch()`, `dm_bufio_release()`, and dirty/flush helpers.
- Important symbols/configuration: `struct dm_buffer`, `struct dm_buffer_cache`, `struct dm_bufio_client`; state bits `B_READING/B_WRITING/B_DIRTY`; clean vs dirty LRUs (`LIST_CLEAN`, `LIST_DIRTY`); memory policy constants like `DM_BUFIO_MEMORY_PERCENT`, `DM_BUFIO_VMALLOC_PERCENT`, `DM_BUFIO_WRITEBACK_RATIO`, `DM_BUFIO_DEFAULT_RETAIN_BYTES`; allocation modes `DATA_MODE_*`; module params expose cache sizing and allocation accounting.
- Dependencies: Linux block layer and bio API, `dm-io`, rbtrees, workqueues, shrinker API, jump labels, and device-mapper helpers from `dm.h`. Per-block cache indexing uses hashed lock sharding (`dm_hash_locks_index()` / `dm_num_hash_locks()`).
- Integration role: foundational cache used by other DM metadata code. It combines fast lookup via per-shard rbtrees with approximate LRU/clock eviction, plus a dual locking model (`mutex`/`rwsem` vs `spinlock`/`rwlock`) for `DM_BUFIO_CLIENT_NO_SLEEP`.
- Risks: concurrency is subtle across client lock, per-tree locks, hold counts, LRU cursor invalidation, and state-bit memory barriers. Error handling frees “bad” buffers opportunistically on release. The no-sleep path cannot wait on I/O, so eviction behavior differs. Visible code smell: `dm_bufio_issue_discard()` uses `block_to_sector(c, count)` for `io_reg.count`, which also adds `c->start`; that looks wrong for a length conversion.
- Study notes: the local `lru_*` implementation is a clock algorithm, not a classic LRU. Writeback is batched through temporary `write_list`s and `blk_plug`. Global cleanup is approximate across all clients, while per-client reclaim is shrinker-driven.

## `sources/bpf-next/drivers/md/dm-builtin.c`
- Purpose: provides a built-in `dm_kobject_release()` so kobject release code does not live in an unloadable module.
- Important symbols/configuration: single exported symbol `dm_kobject_release(struct kobject *kobj)`; it calls `complete(dm_get_completion_from_kobject(kobj))`.
- Dependencies: `dm-core.h` for `dm_get_completion_from_kobject()`, kernel kobject/completion semantics.
- Integration role: solves a DM sysfs/module-lifetime race documented in the file comment. The release callback must remain built into the kernel so a delayed final `kobject_put()` cannot execute code from an unloaded module.
- Risks: almost all correctness is in the placement/lifetime guarantee, not the body. Moving this callback back into a module would reintroduce the unload race.
- Study notes: the long comment is the key artifact here; the implementation is intentionally tiny because the lifetime boundary is the real feature.

## `sources/bpf-next/drivers/md/dm-cache-background-tracker.c`
- Purpose: tracks queued and issued background cache-policy work items, deduplicated by origin block, with per-operation counters and a maximum outstanding-work limit.
- Important symbols/configuration: `struct background_tracker`, `struct bt_work`, atomic counters `pending_promotes/pending_writebacks/pending_demotes`, lists `issued` and `queued`, rb-tree `pending`, and exported APIs `btracker_queue()`, `btracker_issue()`, `btracker_complete()`, `btracker_promotion_already_present()`.
- Dependencies: `dm-cache-background-tracker.h`, `struct policy_work`, external slab `btracker_work_cache`.
- Integration role: mediates between a cache policy deciding work and the core cache target consuming/completing that work. `pwork` support lets a caller get the tracker-owned `policy_work` object immediately.
- Risks: header explicitly says there is no locking; callers must serialize access. `btracker_destroy()` `BUG_ON`s if issued work still exists. The rb-tree ordering is reversed from the usual “smaller goes left” convention, but lookup and insertion use the same comparison, so it is internally consistent.
- Study notes: duplicate work for the same `oblock` is treated as a benign race and rejected with `-EINVAL`, not merged.

## `sources/bpf-next/drivers/md/dm-cache-background-tracker.h`
- Purpose: public internal header for the background tracker used by DM cache policies/core.
- Important symbols/configuration: `struct bt_work` embeds both list/rbtree linkage and `struct policy_work`; exported tracker lifecycle and queue/issue/complete APIs; `extern struct kmem_cache *btracker_work_cache`.
- Dependencies: `dm-cache-policy.h` and kernel list/rbtree types via included headers.
- Integration role: defines the ownership model for background work. `btracker_queue()` copies caller-provided work, `btracker_issue()` returns a tracker-owned pointer, and `btracker_complete()` must receive that same pointer back.
- Risks: the “no locking” contract is easy to violate. `btracker_work_cache` initialization is external to this file pair, so misuse before setup would break allocation paths.
- Study notes: comments clarify the intended split: policy decides work, core performs it, tracker preserves ordering/dedup state in between.

## `sources/bpf-next/drivers/md/dm-cache-block-types.h`
- Purpose: introduces strongly typed block-id wrappers for origin, cache, and discard address spaces.
- Important symbols/configuration: `dm_oblock_t`, `dm_cblock_t`, `dm_dblock_t` are `__bitwise` typedefs plus conversion helpers `to_*()` / `from_*()`.
- Dependencies: `persistent-data/dm-block-manager.h` for `dm_block_t`.
- Integration role: sparse-visible type separation reduces accidental mixing of origin blocks, cache blocks, and discard-bitset indexes across metadata/policy code.
- Risks: safety depends on disciplined use; `__force` casts in helpers mean callers can still subvert type separation if they bypass the helpers.
- Study notes: `dm_cblock_t` is only 32-bit, unlike `dm_oblock_t`/`dm_dblock_t`, which matters for cache-size limits and on-disk packing.

## `sources/bpf-next/drivers/md/dm-cache-metadata.c`
- Purpose: persistent metadata engine for DM cache. It manages the on-disk superblock, transaction lifecycle, mappings, dirty/discard state, policy hints, stats, shared-open semantics, and recovery/abort.
- Important symbols/configuration: `struct cache_disk_superblock`; metadata versions `MIN_CACHE_VERSION` 1 and `MAX_CACHE_VERSION` 2; flag bits `CLEAN_SHUTDOWN` and `NEEDS_CHECK`; mapping bits `M_VALID`/`M_DIRTY`; `struct dm_cache_metadata`; `pack_value()` / `unpack_value()` encode mapping entries as `(oblock << 16) | flags`.
- Dependencies: persistent-data stack (`dm-array`, `dm-bitset`, `dm-space-map`, `dm-transaction-manager`, `dm-block-manager`), block device APIs, refcounting, and policy helpers for hint compatibility.
- Integration role: this is the durable state backend for the cache target. It formats or opens metadata, exposes mutation/read APIs from the header, and keeps a per-`bdev` refcounted singleton so target reloads do not open duplicate metadata/bufio stacks.
- Risks: error paths and transaction boundaries are complex. Version 1 stores dirty state in mapping flags; version 2 stores it in a separate bitset, so callers must respect format differences. Hint reuse is intentionally conservative: only on clean shutdown and matching policy identity. If abort recovery fails, `fail_io` permanently disables most further operations. Visible error-path concern: in `__load_mappings()`, failure from `dm_bitset_cursor_begin()` calls `dm_array_cursor_end(&cmd->hint_cursor)` even when `hints_valid` was false and that cursor was never begun.
- Study notes: commit flow is `dm_tm_pre_commit()` -> copy space-map root -> lock/update superblock -> `dm_tm_commit()`. `dm_cache_metadata_abort()` deliberately recreates the block manager outside `root_lock` to avoid shrinker-related ABBA deadlock.

## `sources/bpf-next/drivers/md/dm-cache-metadata.h`
- Purpose: public metadata interface and constants for DM cache metadata consumers.
- Important symbols/configuration: `DM_CACHE_METADATA_BLOCK_SIZE`, size limits/warning constants, compat flag masks (`DM_CACHE_FEATURE_*_SUPP`, all currently zero), API for open/close, resize, discard loading, mapping mutation/loading, dirty bits, stats, hints, commit, read-only toggles, abort, and “clean when opened” query.
- Dependencies: block-type wrappers, `dm-cache-policy-internal.h`, and metadata space-map definitions.
- Integration role: defines the contract between the cache target/policy code and the persistent metadata backend.
- Risks: feature masks being zero means any future on-disk feature expansion must be wired through these masks carefully. API users must respect transaction sequencing around `dm_cache_commit()` and understand that `dm_cache_metadata_abort()` may transition the object into permanent failure.
- Study notes: the header comment explains hint persistence clearly: hints are policy-scoped, may be lost on policy change, and are not crash-stable.

## `sources/bpf-next/drivers/md/dm-cache-policy-internal.h`
- Purpose: internal convenience layer around `struct dm_cache_policy` plus small shared utilities for policy implementations and callers.
- Important symbols/configuration: inline wrappers such as `policy_lookup_with_work()`, `policy_get_background_work()`, `policy_set_dirty()`, `policy_tick()`, `policy_emit_config_values()`, `policy_allow_migrations()`; bitset helpers `bitset_size_in_bytes()`, `alloc_bitset()`, `clear_bitset()`, `free_bitset()`; declarations for policy factory/registry helpers.
- Dependencies: `dm-cache-policy.h`, `vmalloc`.
- Integration role: centralizes NULL-safe fallback behavior so the rest of DM cache code can treat optional policy methods uniformly. It also exposes the creation/lookup/destroy entry points implemented in `dm-cache-policy.c`.
- Risks: default fallbacks can hide partially implemented policies. `policy_emit_config_values()` emits `"0 "` when no callback exists, which is protocol-sensitive. Bitset allocation uses `vzalloc()`, so very large bitsets can become a memory-pressure point.
- Study notes: `policy_lookup_with_work()` is the most important fallback; it allows older policies to work even if they cannot return immediate migration work objects.

## `sources/bpf-next/drivers/md/dm-cache-policy-smq.c`
- Purpose: implementation of the `smq` cache policy and its aliases `mq`, `cleaner`, and `default`. It uses stochastic multi-queue aging plus a hotspot tracker to decide promotions, demotions, and writebacks.
- Important symbols/configuration: `struct smq_policy`; compact indexed `struct entry`; queue machinery (`entry_space`, `ilist`, `queue`, `entry_alloc`, `smq_hash_table`); constants `NR_HOTSPOT_LEVELS`, `NR_CACHE_LEVELS`, `WRITEBACK_PERIOD`, `DEMOTE_PERIOD`, `HOTSPOT_UPDATE_PERIOD`, `CACHE_UPDATE_PERIOD`, `CLEAN_TARGET`, `FREE_TARGET`. `background_tracker` is used for queued policy work.
- Dependencies: background tracker, policy internal/public headers, kernel hash/jiffies/math/memory APIs, DM logging, module registration.
- Integration role: plugin implementation behind the abstract policy interface. `lookup()` / `lookup_with_work()` serve cache-hit/miss decisions, `get_background_work()` emits queued migrations/writebacks, `complete_background_work()` reconciles queue/hash/allocator state, and module init registers four policy names.
- Risks: this file is very stateful. Entry state spans queue membership, hash presence, allocation ownership, `dirty`, sentinel status, and `pending_work`, all protected by one spinlock. Sentinel-based queue scheduling is compact but hard to reason about. `btracker_work_cache` is external. Visible algorithm concern: `update_promote_levels()` sets `threshold_level = max(threshold_level, NR_HOTSPOT_LEVELS)`, which appears to force `read_promote_level` and `write_promote_level` to zero; that would make promotion extremely permissive and looks suspicious.
- Study notes: hotspot tracking uses larger “hotspot blocks” than cache blocks, so misses train promotion decisions at coarser granularity. Hit bitsets intentionally suppress repeated promotion/level bumps within a tick. `mq` is now effectively an alias to `smq`; its old tunables are accepted only for compatibility and explicitly do nothing.

## `sources/bpf-next/drivers/md/dm-cache-policy.c`
- Purpose: policy type registry, module loading, module refcount acquisition/release, and generic create/destroy/name/version/hint-size wrappers.
- Important symbols/configuration: `register_lock`, `register_list`, `dm_cache_policy_register()`, `dm_cache_policy_unregister()`, `dm_cache_policy_create()`, `dm_cache_policy_destroy()`, `dm_cache_policy_get_name()`, `dm_cache_policy_get_version()`, `dm_cache_policy_get_hint_size()`.
- Dependencies: `dm-cache-policy-internal.h`, `dm.h`, kernel module loader/refcount APIs, slab.
- Integration role: decouples the core cache target from specific policy implementations. Policies are discovered by name, `request_module("dm-cache-%s", name)` is used on demand, and successful instances retain the defining module until destroyed.
- Risks: registration rejects hint sizes other than 0 or 4, so policy ABI is intentionally narrow. `get_policy()` treats refcount acquisition failure like “not usable” and falls back to `request_module()`, which may obscure the root cause in logs.
- Study notes: alias policies are represented via `dm_cache_policy_type.real`; `dm_cache_policy_get_name()` reports the real policy name when an alias was used.

## `sources/bpf-next/drivers/md/dm-cache-policy.h`
- Purpose: public interface contract for DM cache policies and policy-type registration.
- Important symbols/configuration: `enum policy_operation`, `struct policy_work`, `struct dm_cache_policy` method table, `CACHE_POLICY_NAME_SIZE`, `CACHE_POLICY_VERSION_SIZE`, and `struct dm_cache_policy_type`.
- Dependencies: block-type wrappers plus `<linux/device-mapper.h>`.
- Integration role: defines what the cache core expects from a policy: non-blocking lookup, background work production/completion, dirty-state notifications, mapping load/invalidate, optional hints/ticks/configuration, and migration gating.
- Risks: semantic requirements are strict but only documented in comments. In particular, `lookup()` must not block, and `complete_background_work()` must receive the exact same `policy_work *` pointer that was issued. Misusing `private` would couple callers to registry internals.
- Study notes: the interface is designed for embedding; policy implementations typically wrap `struct dm_cache_policy` inside a larger private struct and recover it with `container_of()`.
