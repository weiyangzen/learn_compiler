## `sources/bpf-next/drivers/md/bcache/super.c`
- Purpose: Core bcache lifecycle and metadata path. It validates and reads on-disk superblocks, writes updated superblocks/UUID/priority metadata, creates and tears down cache sets and backing/flash devices, exposes global registration entry points, and coordinates shutdown/reboot behavior.
- Important symbols/configuration: `bcache_magic` and `invalid_uuid` define disk-format sentinels; `get_bucket_size()`, `read_super_common()`, and `read_super()` enforce superblock invariants across versioned formats and feature bits; `__write_super()`, `bch_write_bdev_super()`, and `bcache_write_super()` serialize metadata writes via closures and per-object semaphores; UUID persistence is centered on `uuid_io()`, `uuid_read()`, `__uuid_write()`; priority/generation persistence is centered on `prio_io()`, `bch_prio_write()`, `prio_read()`.
- Dependencies/integration: Pulls heavily on bcache internals from `bcache.h`, `btree.h`, `request.h`, `writeback.h`, `features.h`; integrates with block-layer bios, folios, gendisks, sysfs links, kthreads, workqueues, reboot notifier, and global device registration. `register_bcache()` is the external sysfs-driven ingestion path for both cache devices and backing devices.
- Risks: Many state transitions are lock/closure sensitive (`bch_register_lock`, per-superblock semaphores, attachment flags). Error paths mix async teardown, `kobject_put()`, `folio_put()`, and `fput()`, so lifetime bugs are a key review area. Superblock version/feature handling is compatibility-critical, especially around large-bucket feature variants and read-only fallback.
- Study notes: Follow flows separately: registration (`register_bcache()` -> `register_bdev()` / `register_cache()`), cache-set startup (`run_cache_set()`), and teardown (`bch_cache_set_stop()` / `bcache_device_stop()`). The reboot path is notable because it deliberately stops devices without holding `bch_register_lock` to avoid deadlock.

## `sources/bpf-next/drivers/md/bcache/sysfs.c`
- Purpose: Implements sysfs read/write interfaces for cached devices, flash-only volumes, cache sets, internal cache-set diagnostics, and cache devices.
- Important symbols/configuration: Static string tables define user-visible enums such as `bch_cache_modes`, `bch_stop_on_failure_modes`, `cache_replacement_policies`, and `error_actions`. `SHOW/STORE` handlers map attributes to fields and control paths. Attribute arrays plus `ATTRIBUTE_GROUPS()` and `KTYPE()` define the exported sysfs ABI.
- Dependencies/integration: Relies on `sysfs.h` macros for boilerplate and type-safe formatting/parsing, on `writeback.h` for writeback knobs, and on core lifecycle helpers from `super.c` such as `bch_cached_dev_attach()`, `bch_cache_set_stop()`, `bcache_write_super()`, `bch_uuid_write()`, and `bch_flash_dev_create()`.
- Risks: Many stores directly mutate live runtime state and sometimes persistent metadata in the same path, e.g. label changes update both backing-device superblock and cache-set UUID table. Locking is split between `STORE_LOCKED` wrappers and extra logic after `__cached_dev_store()`, so race review should focus on writeback thread state, delayed work scheduling, and detach/stop interactions.
- Study notes: Treat this file as the operational control surface. The largest semantic areas are cached-device writeback tuning, cache-set error/gc controls, and cache replacement policy selection. Internal-vs-public cache-set kobjects are separate sysfs groupings backed by the same show/store logic.

## `sources/bpf-next/drivers/md/bcache/sysfs.h`
- Purpose: Macro layer for defining bcache sysfs attributes, ktypes, and standardized show/store helpers.
- Important symbols/configuration: `KTYPE`, `SHOW`, `STORE`, `SHOW_LOCKED`, and `STORE_LOCKED` generate the sysfs plumbing; `read_attribute`, `write_attribute`, `rw_attribute` define attribute objects; `sysfs_print*`, `sysfs_strtoul*`, `strtoul_or_return`, and `strtoi_h_or_return` centralize formatting and parsing behavior.
- Dependencies/integration: Assumes global `bch_register_lock` exists and that helpers like `bch_hprint()`, `strtoi_h()`, and `sysfs_emit()` are available. This header is the common ABI-construction layer used throughout `sysfs.c`.
- Risks: These macros hide control flow with early `return`, so handler readability depends on knowing the macro contract. `sysfs_print()` uses type matching on `typeof(var)`, which is convenient but brittle if a caller passes an unexpected type.
- Study notes: Read this before `sysfs.c`; most of the apparent magic there comes from these macros, especially the per-attribute dispatch style.

## `sources/bpf-next/drivers/md/bcache/trace.c`
- Purpose: Instantiates and exports bcache tracepoints.
- Important symbols/configuration: `CREATE_TRACE_POINTS` causes `<trace/events/bcache.h>` definitions to emit tracepoint objects; the file then `EXPORT_TRACEPOINT_SYMBOL_GPL()` for request, bypass, read/write, journal, btree, GC, allocation, and writeback events.
- Dependencies/integration: Minimal direct logic; it bridges internal instrumentation sites elsewhere in bcache to the kernel tracing subsystem and GPL consumers.
- Risks: No complex control flow here; the main compatibility point is the tracepoint symbol set, which is effectively part of tracing/tooling expectations.
- Study notes: Use this as the index of observability hooks available for runtime analysis of bcache behavior.

## `sources/bpf-next/drivers/md/bcache/util.c`
- Purpose: Miscellaneous helpers shared across bcache: human-readable numeric parsing/printing, UUID parsing, time statistics, rate limiting, and BIO page/vector helpers.
- Important symbols/configuration: `STRTO_H` generates suffixed-size parsers supporting `k/m/g/...` multipliers; `bch_hprint()` formats scaled values for sysfs; `bch_parse_uuid()` tolerates punctuation while extracting hex nybbles; `bch_time_stats_update()` maintains EWMA-ish timing stats; `bch_next_delay()` implements bounded rate pacing; `bch_bio_map()` and `bch_bio_alloc_pages()` prepare bios for mapped buffers/pages.
- Dependencies/integration: Used by sysfs formatting/parsing, writeback pacing, metadata I/O, and general utility paths. Depends on block-layer bio internals and `local_clock()`.
- Risks: The numeric parsers are strict about trailing characters and overflow, which is good for ABI hygiene but easy to misuse. `bch_bio_map()` intentionally touches `bio->bi_io_vec`/`bi_vcnt` directly, so callers must honor its “fresh bio / empty bvec table” precondition.
- Study notes: This file supplies several small but ABI-visible behaviors, especially size-suffixed sysfs inputs and `bch_hprint()` output formatting.

## `sources/bpf-next/drivers/md/bcache/util.h`
- Purpose: Shared utility header exposing debug helpers, generic heap/FIFO/array-allocator macros, parse/format helpers, time-stat and rate-limit helpers, RB-tree helpers, CRC helper, and writeback-related inline utilities.
- Important symbols/configuration: `DECLARE_HEAP` / `DECLARE_FIFO` macros implement non-locking in-memory data structures; `strtoi_h()` dispatches to sized parsers; `sysfs_print_time_stats` and related macros define time-stat sysfs ABI patterns; `struct bch_ratelimit` plus `bch_ratelimit_reset()` support pacing; `bch_crc64()` wraps `crc64_be`; `fract_exp_two()` is a pseudo-exponential helper.
- Dependencies/integration: This is a broad dependency hub for the rest of bcache, particularly sysfs, allocator/cache bookkeeping, and rate-control code.
- Risks: Macro-heavy code hides types and side effects; several helpers assume power-of-two sizes or caller discipline. The generic containers are deliberately non-locking and easy to misuse outside the intended synchronization context.
- Study notes: For understanding bcache internals, this header explains many local idioms that would otherwise look bespoke in the .c files.

## `sources/bpf-next/drivers/md/bcache/writeback.c`
- Purpose: Background writeback engine for dirty cached data, including rate computation, delayed rate updates, dirty-key scanning, ordered read-from-cache then write-to-backing flow, and dirty-sector initialization.
- Important symbols/configuration: `__calc_target_rate()` computes per-backing-device dirty budget share; `__update_writeback_rate()` is the PI-like controller, with extra fragmentation-based proportional override; `update_writeback_rate()` is the delayed work driver; `read_dirty()` batches dirty extents and launches async read/write closures; `bch_writeback_thread()` is the long-lived worker; `bch_sectors_dirty_init()` reconstructs dirty accounting from btree state.
- Dependencies/integration: Integrates with btree iteration/keybufs, closure framework, workqueues, block-layer bios, dirty accounting helpers in `writeback.h`, and cache-set GC triggers. Tracepoint `trace_bcache_writeback()` marks per-key activity.
- Risks: Concurrency is dense: writeback thread, delayed work, detach, cache-set shutdown, and superblock state transitions interact. The dirty I/O pipeline encodes error signaling by clearing `KEY_DIRTY`, which is subtle. Dirty-count initialization uses multiple kthreads and root traversal, so lifetime and locking around `c->root` matter.
- Study notes: Separate control plane from data plane. Control plane is the rate controller and delayed work. Data plane is `read_dirty_submit()` -> `write_dirty()` -> `write_dirty_finish()`. The fragmentation-aware rate override is one of the more nontrivial policy additions.

## `sources/bpf-next/drivers/md/bcache/writeback.h`
- Purpose: Constants, structs, inline helpers, and exported prototypes for bcache writeback.
- Important symbols/configuration: Cutoff thresholds (`CUTOFF_WRITEBACK*`), rate update timing constants, auto-GC and fragmentation thresholds, and dirty-init thread cap define policy limits. `struct bch_dirty_init_state` coordinates parallel dirty scanning. `should_writeback()` encodes the high-level decision gate for caching writes in writeback mode.
- Dependencies/integration: Inlines depend on `struct cached_dev`, `struct bcache_device`, and cache-set GC stats. `bch_writeback_add()` bridges fast-path dirtying to persistent state change and thread wakeup.
- Risks: `should_writeback()` mixes mode, detach, congestion, request flags, and partial-stripe policy in one inline, so behavior changes here are system-wide. `offset_to_stripe()` logs and fails on out-of-range offsets, making stripe-size correctness important for all callers.
- Study notes: This header is the compact policy summary for writeback mode. Read it before the implementation if the goal is understanding decision conditions rather than mechanics.

## `sources/bpf-next/drivers/md/dm-audit.c`
- Purpose: Emits Linux audit records for device-mapper control and event operations.
- Important symbols/configuration: `dm_audit_log_start()` guards all work on `audit_enabled` and initializes the common `module=... op=...` prefix. `dm_audit_log_ti()` logs target-oriented control/event records and includes target error text for `AUDIT_DM_CTRL`. `dm_audit_log_bio()` logs BIO-oriented events with device major/minor and sector.
- Dependencies/integration: Built on the kernel audit subsystem and DM core objects (`dm_target`, `mapped_device`, `dm_disk`). Exported symbols make these helpers reusable by other DM modules.
- Risks: Audit emission is best-effort; null `audit_buffer` simply drops the record. Control-path logs expose `ti->error` text directly, so message quality depends on target implementations.
- Study notes: Small file, but it defines the actual audit payload shape for DM-related records.

## `sources/bpf-next/drivers/md/dm-audit.h`
- Purpose: Public interface for DM audit logging, with CONFIG-gated no-op fallbacks.
- Important symbols/configuration: `dm_audit_log_bio()` and `dm_audit_log_ti()` are the core entry points; wrappers `dm_audit_log_ctr()`, `dm_audit_log_dtr()`, and `dm_audit_log_target()` standardize operation strings for common target lifecycle/events.
- Dependencies/integration: Includes both DM and audit headers; consumers can call wrappers without carrying audit-specific logic.
- Risks: None substantial in the header itself; the key ABI point is that when `CONFIG_DM_AUDIT` is off, all calls compile away, so callers must not depend on side effects.
- Study notes: This is a clean example of optional instrumentation API design in kernel code.

## `sources/bpf-next/drivers/md/dm-bio-prison-v1.c`
- Purpose: Original DM bio-prison implementation plus deferred-set machinery. It serializes/confines bios by keyed block ranges and allows later release/error propagation; deferred sets gate work until earlier references drain.
- Important symbols/configuration: `struct dm_bio_prison` shards cells across hashed `prison_region`s, each with an RB-tree and spinlock. `cmp_keys()` defines overlap semantics for `dm_cell_key`. `dm_bio_detain()` inserts or joins a cell; `dm_cell_release*()` and `dm_cell_error()` release queued bios. Deferred work uses `struct dm_deferred_set`, ring-like `entries[64]`, and `__sweep()`.
- Dependencies/integration: Depends on `dm.h`, both v1/v2 headers, mempools, RB-trees, bio lists, and hashed lock helpers from DM core. Exports many GPL symbols used by thin provisioning or snapshot-style targets.
- Risks: Correctness depends on range validity and overlap ordering in `cmp_keys()`. Deferred-set behavior is subtle: `current_entry` and `sweeper` form a moving window, and work deferral depends on count transitions. Locking is spinlock-based and IRQ-safe, so callers must avoid sleeping assumptions.
- Study notes: The prison abstraction is “keyed wait queue by overlapping block range.” The deferred-set abstraction is separate and solves ordering of follow-on work, not bio detention itself.

## `sources/bpf-next/drivers/md/dm-bio-prison-v1.h`
- Purpose: Public API and data definitions for the v1 bio prison and deferred set.
- Important symbols/configuration: `struct dm_cell_key` defines range keys across virtual/physical devices; `BIO_PRISON_MAX_RANGE` and `_SHIFT` constrain valid ranges; `struct dm_bio_prison_cell` is exposed so callers can manage allocation/lifetime; deferred-set types/functions expose a second synchronization primitive.
- Dependencies/integration: Pulls in DM metadata types (`dm_block_t`, `dm_thin_id`), bios, and RB-tree definitions. Consumers allocate cells, detain bios, then release/error them later.
- Risks: Header comments are part of the behavioral contract, especially around valid range requirements and mempool allocation semantics. Callers that ignore `dm_cell_key_has_valid_range()` risk undefined prison behavior.
- Study notes: The API is intentionally low-level; understanding the comments is necessary because ownership and return-value conventions are not obvious from names alone.

## `sources/bpf-next/drivers/md/dm-bio-prison-v2.c`
- Purpose: Second-generation bio prison with explicit shared/exclusive lock levels, quiescing support, and a single global RB-tree protected by one spinlock.
- Important symbols/configuration: `dm_cell_get_v2()` grants or defers shared access based on exclusive-lock level; `dm_cell_lock_v2()` acquires exclusive locks and may require quiescing; `dm_cell_quiesce_v2()` queues a continuation after shared holders drain; `dm_cell_lock_promote_v2()` raises exclusive level; `dm_cell_unlock_v2()` releases held bios and possibly erases the cell.
- Dependencies/integration: Uses workqueues for deferred continuation execution, mempool-backed cell allocation, and RB-tree lookup by overlapping range key. Exports GPL symbols for DM clients that need more nuanced lock semantics than v1.
- Risks: Starvation is explicitly acknowledged in comments for lock promotion and shared-lock granting. Because all cells share one prison-wide spinlock, scalability differs materially from v1’s sharded design.
- Study notes: Conceptually, v2 shifts from “one holder plus queued inmates” to “range lock manager with shared/exclusive levels and delayed continuation.”

## `sources/bpf-next/drivers/md/dm-bio-prison-v2.h`
- Purpose: Public API and type definitions for v2 bio prison.
- Important symbols/configuration: `struct dm_cell_key_v2` mirrors v1 range identity. `struct dm_bio_prison_cell_v2` carries lock state (`exclusive_lock`, `exclusive_level`, `shared_count`, `quiesce_continuation`) plus queued bios. Function comments document ownership and whether the preallocated cell was consumed.
- Dependencies/integration: Requires DM metadata types, bios, RB-trees, and workqueues. Consumers use it as a lock/quiesce primitive around overlapping block ranges.
- Risks: The API depends heavily on caller interpretation of return values (`bool` vs `int`) and cell ownership. Misunderstanding “granted vs detained” or “returning ownership of cell” will leak or double-free cells.
- Study notes: Read the comments closely; they define the lock protocol more clearly than the implementation names do.

## `sources/bpf-next/drivers/md/dm-bio-record.h`
- Purpose: Tiny helper header for recording and restoring mutable `struct bio` state so DM targets can resubmit bios safely.
- Important symbols/configuration: `struct dm_bio_details` snapshots device, flags, iterator, completion state, and optional integrity payload. `dm_bio_record()` captures fields; `dm_bio_restore()` writes them back.
- Dependencies/integration: Intended for DM targets such as multipath-like retry/resubmit paths; conditionally includes integrity payload fields when `CONFIG_BLK_DEV_INTEGRITY` is enabled.
- Risks: Only the listed mutable fields are preserved. If a target mutates or depends on other BIO state across retries, this helper is insufficient by itself.
- Study notes: This file is effectively part of DM retry semantics and is ABI-relevant because it defines what “restore original bio state” means in this subsystem subset.
