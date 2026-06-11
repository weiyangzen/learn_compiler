## `sources/bpf-next/drivers/md/dm-pcache/cache_segment.c`
- Purpose: manages per-segment persistent metadata for `dm-pcache` cache segments: loading/writing segment info, generation control, allocation from the cache segment bitmap, and invalidation on last reference drop.
- Important symbols: `cache_seg_info_write/load()` implement double-buffered metadata selection via `PCACHE_META_INDEX_MAX`; `cache_seg_ctrl_write/load()` persist `gen/gen_seq/gen_index`; `cache_seg_init()` zeroes new on-media state and seeds empty kset data; `get_cache_segment()` allocates a free segment from `cache->seg_map`; `cache_seg_put()` invalidates the segment when `refs` reaches zero.
- Dependencies: relies on `CACHE_DEV_SEGMENT()` address arithmetic, `pcache_meta_find_latest()` / `pcache_meta_crc()` from internal metadata helpers, pmem primitives (`memcpy_flushcache`, `pmem_wmb`), and cache/backing/workqueue helpers such as `pcache_defer_reqs_kick()` and `queue_work()`.
- Integration role: this is the lifetime boundary between logical cache segment objects and durable segment state. It feeds higher cache layers with reusable segment slots and preserves traversal linkage through `next_seg`.
- Risks: control metadata writes are intentionally unlocked; correctness depends on the documented single-threaded init/final-put assumptions. `cache_seg_invalidate()` clears the allocation bit before async cleanup finishes, so correctness depends on generation tracking elsewhere to reject stale references. `get_cache_segment()` only marks a bit and returns the existing struct, so callers must ensure the returned segment is reinitialized appropriately.
- Study notes: the persistence pattern is two-slot metadata with CRC+sequence for crash recovery. The segment generation counter appears to be the primary stale-reference guard after reuse.

## `sources/bpf-next/drivers/md/dm-pcache/cache_writeback.c`
- Purpose: implements background writeback from persistent cache media to the backing device by scanning dirty ksets from `dirty_tail`, decoding keys, and issuing backing-device writes.
- Important symbols: `cache_writeback_fn()` is the delayed-work driver; `is_cache_clean()` validates on-media kset magic and CRC; `cache_kset_insert_tree()` decodes a kset into `writeback_key_tree`; `cache_wb_tree_writeback()` drains that tree and tracks completion through `writeback_ctx`; `writeback_ctx_end()` advances `dirty_tail` only after all writes succeed.
- Dependencies: uses backing-device request APIs (`backing_dev_req_create/submit/flush`), cache tree/key helpers, pmem reads via `copy_mc_to_kernel`, and workqueue/delayed-work infrastructure.
- Integration role: this is the writeback-mode durability pipeline for `dm-pcache`; it converts persisted cache index entries into real backing writes and advances the durable dirty-tail cursor.
- Risks: `is_cache_clean()` treats read/corruption failures as “clean” and simply delays retry, which avoids crashes but may stall progress. `cache_wb_tree_writeback()` deletes keys immediately after submission, so correctness relies on backing requests carrying complete write parameters. `last_kset_writeback()` trusts `next_cache_seg_id` from media without visible bounds checking here.
- Study notes: the design batches one kset at a time, builds an RB-tree of keys, then coalesces writes per key. `pending` starts at `1` in `cache_wb_tree_writeback()` so the completion path can unify “no writes submitted” and “all writes finished”.

## `sources/bpf-next/drivers/md/dm-pcache/dm_pcache.c`
- Purpose: top-level device-mapper target implementation for `pcache`, including constructor/destructor, I/O mapping, deferred request handling, status reporting, and module registration.
- Important symbols: `dm_pcache_ctr()` allocates `struct dm_pcache`, parses args, starts cache/backing/cache-core subsystems, and configures DM target fields; `dm_pcache_map_bio()` wraps each bio in `struct pcache_request`; `pcache_req_put()`/`end_req()` implement refcounted completion and `-EBUSY` deferral; `defered_req_fn()` retries queued requests; `dm_pcache_status()` emits runtime and table state.
- Dependencies: device-mapper core APIs (`dm_get_device`, `dm_register_target`, `dm_per_bio_data`, `DMEMIT`), the local cache/backing/cache_dev subsystems, workqueues, and block-layer bio completion helpers.
- Integration role: coordinates the whole `dm-pcache` stack. It is the public DM target surface and the place where cache-full/backpressure becomes deferred request scheduling instead of direct completion.
- Risks: deferred-request logic depends on `pcache_cache_handle_req()` returning `-EBUSY` only for retryable conditions. Constructor/status have a possible naming mismatch: option parsing accepts `data_crc`, while table status emits `crc`. Shutdown waits only on `inflight_reqs`; any hidden background work must already be drained by subsystem stop functions.
- Study notes: request completion is intentionally multi-stage: cache path may retain references, requeue, or complete inline. The target only supports non-live table loading (`md->map` check).

## `sources/bpf-next/drivers/md/dm-pcache/dm_pcache.h`
- Purpose: shared public header for the `dm-pcache` target, defining the main target object, request object, state helpers, and logging wrappers.
- Important symbols: `struct dm_pcache` embeds `pcache_cache_dev`, `pcache_backing_dev`, `pcache_cache`, parsed options, deferred-request list/workqueue state, and inflight accounting; `struct pcache_request` carries per-bio offset/length/refcount/status; `pcache_is_stopping()` gates background work.
- Dependencies: requires device-mapper types and the embedded cache/backing/cache_dev structure definitions from other local headers.
- Integration role: glue layer that lets submodules recover the parent target via `CACHE_DEV_TO_PCACHE`, `BACKING_DEV_TO_PCACHE`, and `CACHE_TO_PCACHE`, and gives all submodules a common request/logging contract.
- Risks: state is only two-valued (`RUNNING`/`STOPPING`), so callers must not assume finer-grained lifecycle states. Logging macros dereference `pcache->ti->table->md->name`, so they require a fully initialized target.
- Study notes: this header shows the ownership model clearly: a DM target owns both storage endpoints and one cache instance, while bios are wrapped into refcounted `pcache_request`s.

## `sources/bpf-next/drivers/md/dm-pcache/pcache_internal.h`
- Purpose: internal constants, logging macros, metadata header format, and helpers for persistent metadata validation/recovery.
- Important symbols: `struct pcache_meta_header` (`crc`, `seq`, `version`, `res`); `PCACHE_META_INDEX_MAX` defines the two-slot metadata scheme; `pcache_meta_crc()` computes CRC excluding the CRC field; `pcache_meta_seq_after()` handles 8-bit sequence wrap; `pcache_meta_find_latest()` scans mirrored metadata slots and returns the newest valid copy.
- Dependencies: Linux CRC32C, pmem-safe copy helper `copy_mc_to_kernel`, and kernel error-pointer conventions.
- Integration role: foundational ABI for all `dm-pcache` on-media metadata records. Other files treat this as the crash-consistency mechanism for small control structures.
- Risks: `pcache_meta_find_latest()` trusts caller-provided `meta_size`/`meta_max_size` relationships; wrong sizes would mis-scan media. Sequence comparison is wrap-safe only under the usual “distance < 128” assumption. Version is present in the header but not validated anywhere visible here.
- Study notes: this file is the key to understanding persistence semantics: each metadata object is written to alternating slots, then recovered by CRC+sequence rather than in-place updates.

## `sources/bpf-next/drivers/md/dm-pcache/segment.c`
- Purpose: low-level segment data movement and initialization helpers for persistent cache segments.
- Important symbols: `segment_copy_to_bio()` reads segment data into a bio via `_copy_mc_to_iter`; `segment_copy_from_bio()` writes from a bio into pmem via `_copy_from_iter_flushcache` plus `pmem_wmb`; `pcache_segment_init()` wires a `pcache_segment` to a cache-device segment address and sets its type/data window.
- Dependencies: dax/pmem copy helpers, bio iterator APIs, and segment metadata setters from `segment.h`.
- Integration role: abstracts raw segment I/O for higher cache code so it can operate on offsets within a segment rather than directly on pmem addresses.
- Risks: no explicit bounds checks on `data_off/data_len` here; callers must guarantee valid ranges. Failures from machine-check-aware copy helpers surface as `-EIO`, so upper layers must treat them as media integrity faults.
- Study notes: the split between `segment.data` and `segment.data_size` reflects reserved front-of-segment metadata/control space.

## `sources/bpf-next/drivers/md/dm-pcache/segment.h`
- Purpose: defines the segment metadata layout, flags, position helpers, init options, and data-copy function prototypes.
- Important symbols: `struct pcache_segment_info` is the on-media per-segment record; `PCACHE_SEG_INFO_FLAGS_HAS_NEXT` and `PCACHE_SEG_INFO_FLAGS_TYPE_MASK` encode linkage and type; `segment_info_set_type/get_type()` use bitfield helpers; `struct pcache_segment` describes one segment’s mapped data region.
- Dependencies: `pcache_internal.h` for metadata header and shared constants, Linux bio and bitfield support.
- Integration role: shared contract between generic segment code and specialized cache-segment logic. It defines the minimal on-media schema visible in this subset.
- Risks: type is packed into `flags`, so flag manipulation outside helpers could corrupt it. `segment_pos_advance()` hard-asserts with `BUG_ON`, making caller mistakes fatal.
- Study notes: only `PCACHE_SEGMENT_TYPE_CACHE_DATA` is visible here, suggesting segment typing is extensible even if this subset only uses cache-data segments.

## `sources/bpf-next/drivers/md/dm-ps-historical-service-time.c`
- Purpose: device-mapper multipath path selector that estimates future latency using an exponentially weighted moving average of historical service time plus outstanding I/O count, with stale-path probing logic.
- Important symbols: `fixed_power()` and `fixed_ema()` implement fixed-point EMA math; `selector.weights[]` precomputes decay values by time bucket; `hst_compare()` is the core choice heuristic, combining service estimate, outstanding count, threshold multiplier, and stale-path rules; `hst_start_io()`/`hst_end_io()` maintain per-path outstanding count and historical latency.
- Dependencies: DM path-selector API, `ktime_get_ns()`, list/spinlock primitives, and kernel fixed-point arithmetic conventions.
- Integration role: plugs into DM multipath as an adaptive selector intended to avoid permanently starving stale-but-recoverable paths while still favoring low estimated service time.
- Risks: comparison math can still be subtle around overflow and stale logic; the code mitigates large `outstanding` counts by shifting but only after a threshold. `repeat_count` is parsed and stored but not used in the selection/start/end logic shown here. Time-bucket truncation trades precision for cost.
- Study notes: the stale-path branch is the differentiator versus simpler selectors: unloaded stale paths can receive probe traffic even if their historical estimate is poor.

## `sources/bpf-next/drivers/md/dm-ps-io-affinity.c`
- Purpose: multipath selector that maps CPUs to preferred paths via cpumasks, aiming for NUMA/locality-aware path choice.
- Important symbols: `struct selector.path_map[cpu]` is the direct CPU→path lookup table; `ioa_add_path()` parses a cpumask string and populates both `path_map` and `path_mask`; `ioa_select_path()` prefers the current CPU’s path, then any path on the same NUMA node, then any non-failed mapped path; `map_misses` counts CPUs with no direct mapping.
- Dependencies: DM path-selector API, cpumask allocation/parsing helpers, CPU/NUMA helpers (`get_cpu`, `cpu_to_node`, `cpumask_of_node`), and refcounting.
- Integration role: specialized selector for deployments where path performance tracks CPU locality or queue affinity rather than request depth/latency.
- Risks: failure state is a plain `bool` with no locking, so it relies on relaxed visibility being acceptable. `path_map` only allows one path per CPU; later overlaps are ignored with warnings. Selection uses `get_cpu()`/`put_cpu()`, so it temporarily disables preemption during lookup.
- Study notes: reference counting is tied to the number of CPU slots pointing at a `path_info`, not just DM path lifetime, which is why `ioa_free_path()` decrements per-CPU ownership.

## `sources/bpf-next/drivers/md/dm-ps-queue-length.c`
- Purpose: classic DM multipath selector that chooses the valid path with the fewest in-flight I/Os.
- Important symbols: `struct path_info.qlen` tracks in-flight count; `ql_select_path()` scans valid paths for minimum `qlen` and rotates the winner to the tail to break ties fairly; `ql_start_io()`/`ql_end_io()` increment/decrement the queue length.
- Dependencies: DM path-selector API, list management, spinlocks, atomics.
- Integration role: simple load-based selector for environments where request count is a sufficient proxy for path congestion.
- Risks: `repeat_count` is parsed for compatibility but forced to `1` if larger and is not used in runtime selection. Path choice is count-based only, ignoring I/O size and latency heterogeneity.
- Study notes: this is the minimal “least outstanding requests” policy; compare with `service-time`, which adds throughput weighting, and `historical-service-time`, which adds latency history.

## `sources/bpf-next/drivers/md/dm-ps-round-robin.c`
- Purpose: simplest multipath selector, cycling through currently valid paths in order.
- Important symbols: `rr_add_path()` stores a per-path `repeat_count` but normalizes any value over `1` back to `1`; `rr_select_path()` picks the head of `valid_paths` and moves it to the tail; `rr_fail_path()` / `rr_reinstate_path()` shuttle paths between valid and invalid lists.
- Dependencies: DM path-selector API, list/spinlock primitives.
- Integration role: baseline selector with no load or latency awareness, useful as a simple fairness policy.
- Risks: there is no I/O start/end accounting, so it cannot react to path slowness or load. `repeat_count` exists mainly for old interface compatibility, not actual weighted rotation in this implementation.
- Study notes: this file is useful as the control case for comparing richer selectors; the data model is intentionally minimal.

## `sources/bpf-next/drivers/md/dm-ps-service-time.c`
- Purpose: throughput-oriented multipath selector estimating path cost as `(in_flight_size + incoming) / relative_throughput`.
- Important symbols: `relative_throughput` is the static per-path weight; `in_flight_size` tracks total outstanding bytes; `st_compare_load()` implements the service-time comparison with overflow avoidance; `st_start_io()`/`st_end_io()` update in-flight byte totals.
- Dependencies: DM path-selector API, atomics, list/spinlock primitives.
- Integration role: middle ground between queue-length and historical-service-time: it is dynamic with respect to outstanding load, but uses configured throughput weights instead of learned latency history.
- Risks: static `relative_throughput` must be tuned externally; bad values skew selection. Arithmetic explicitly guards against overflow only after a threshold shift, so extreme loads still deserve attention. Paths with `relative_throughput == 0` are effectively deprioritized unless alternatives are equally unusable.
- Study notes: selection is size-aware, unlike `queue-length`, because it counts bytes rather than request count.

## `sources/bpf-next/drivers/md/dm-raid.c`
- Purpose: large device-mapper RAID target covering RAID0/1/10/4/5/6 construction, metadata superblock handling, takeover and reshape logic, runtime status/messages, suspend/resume integration, and MD personality orchestration.
- Important symbols/configuration: `struct raid_set` is the core object embedding `mddev`, target flags, reshape/takeover parameters, journal device, and per-device `raid_dev`s. Constructor-option infrastructure is built around `CTR_FLAG_*`, valid-flag masks per RAID level, `raid_types[]`, and parsers such as `parse_raid_params()` / `parse_dev_params()`. On-disk metadata is `struct dm_raid_superblock`, with v1.9.0 extensions gated by `FEATURE_FLAG_SUPPORTS_V190`.
- Dependencies: deep integration with MD (`mddev`, personalities, bitmap, raid1/5/10 code), DM target APIs, block devices, workqueues, and superblock I/O. Many helpers assume MD semantics such as `md_run`, `md_start`, reshape callbacks, recovery flags, and bitmap ops.
- Integration role: this is the DM wrapper that translates table lines and runtime messages into MD array state, persists/loads DM-specific superblocks, validates redundancy, and coordinates reshape/takeover workflows around MD personalities.
- Risks: constructor logic is state-heavy and full of interdependent flags; subtle combinations can change behavior materially. Reshape/takeover paths rely on correct superblock interpretation and careful data-offset handling for out-of-place reshape. Superblock compatibility checking is strict, and old metadata blocks some conversions. Capacity/reshape logic is especially error-prone because it mixes requested geometry, current geometry, and MD runtime geometry.
- Study notes: key study areas are `parse_raid_params()`, `analyse_superblocks()`, `rs_setup_takeover()/rs_setup_reshape()`, and the suspend/preresume/resume flow. The file is effectively a policy/translation layer on top of MD rather than a standalone RAID implementation.

## `sources/bpf-next/drivers/md/dm-raid1.c`
- Purpose: DM “mirror” target implementation built around region-based dirty logging, async read balancing, mirrored writes, and background recovery/resynchronization.
- Important symbols: `struct mirror_set` owns bio queues, dirty-region hash `rh`, `dm_kcopyd`/`dm_io` clients, recovery workers, mirror list, and feature flags (`DM_RAID1_HANDLE_ERRORS`, `DM_RAID1_KEEP_LOG`). `mirror_ctr()` parses dirty-log config, mirror legs, and optional features; `mirror_map()` routes reads directly when safe and queues writes; `do_mirror()` is the main worker draining queued reads/writes/failures and driving recovery.
- Dependencies: DM target APIs, dirty-log subsystem, region hash, kcopyd, dm-io, workqueues/timers, and block-layer bio helpers.
- Integration role: provides classic mirrored-block semantics above multiple component devices, using the region hash and dirty log to track sync state and drive recovery.
- Risks: error handling mode materially changes semantics. Without `handle_errors`, some failures are tolerated more optimistically; with `keep_log`, failed writes can hold or fail I/O instead of pretending success. Recovery, suspend, and delayed I/O interact tightly, so ordering bugs here would be high impact.
- Study notes: understand the three write-region states (`CLEAN`, `DIRTY`, `NOSYNC`/recovering) together with `dm_region_hash`. Read retry behavior depends on `dm_bio_record` state being available from per-bio data.

## `sources/bpf-next/drivers/md/dm-region-hash.c`
- Purpose: generic region-state tracker used by mirrored targets to coordinate dirty/clean/nosync/recovering state, delayed bios, and bounded parallel recovery.
- Important symbols: `struct dm_region_hash` holds the persistent dirty log, hash buckets, region lists (`clean_regions`, `quiesced_regions`, `recovered_regions`, `failed_recovered_regions`), recovery semaphore, and callbacks back into the owner target. `struct dm_region` tracks per-region state, pending count, and delayed bios. Core APIs include `dm_rh_inc_pending()`, `dm_rh_dec()`, `dm_rh_recovery_prepare/start/end()`, `dm_rh_mark_nosync()`, and `dm_rh_update_states()`.
- Dependencies: DM dirty-log interface, Linux lists/locks/mempools/vmalloc, and caller-supplied callbacks for dispatching delayed bios and waking workers.
- Integration role: this is the state machine that lets `dm-raid1` and similar code separate I/O handling from sync bookkeeping. It decides when a region can be marked clean, when writes must be delayed, and when recovery work can start.
- Risks: concurrency is intricate: hash-table membership is protected by `hash_lock`, while region state/list membership uses `region_lock`. `flush_failure` globally forces later regions to remain `NOSYNC` until resync. Allocation can fall back to `GFP_NOIO | __GFP_NOFAIL`, so memory pressure behavior is intentionally aggressive.
- Study notes: the most important invariants are that clean regions may be dropped from the hash, `pending == 0` is the gate for quiescing/cleaning, and delayed bios are replayed only after recovery completion via `complete_resync_work()`.
