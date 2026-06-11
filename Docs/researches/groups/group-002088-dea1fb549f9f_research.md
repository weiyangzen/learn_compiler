## `sources/bpf-next/drivers/md/dm-vdo/indexer/volume.c`
- Purpose: implements persistent chapter/page I/O for the UDS/VDO index volume: page addressing, page cache, async page-read queue, chapter write path, cache invalidation, and rebuild-time chapter probing/boundary discovery.
- Important symbols/config:
  - Layout helpers: `map_to_page_number`, `map_to_chapter_number`, `map_to_physical_page`, `is_record_page`.
  - Cache/read-queue limits: `MAX_BAD_CHAPTERS`, `VOLUME_CACHE_MAX_ENTRIES`, `VOLUME_CACHE_QUEUED_FLAG`, `VOLUME_CACHE_MAX_QUEUED_READS`.
  - Cache concurrency: `union invalidate_counter`, `begin_pending_search`, `end_pending_search`, `wait_for_pending_searches`, `get_page_and_index`.
  - Async read path: `enqueue_read`, `reserve_read_queue_entry`, `process_entry`, `release_queued_requests`, `read_thread_function`.
  - Lookup path: `search_record_page`, `search_cached_index_page`, `uds_search_cached_record_page`, `uds_search_volume_page_cache`.
  - Write path: `write_index_pages`, `write_record_pages`, `encode_record_page`, `uds_write_chapter`.
  - Rebuild/discovery: `probe_chapter`, `find_real_end_of_volume`, `find_chapter_limits`, `uds_find_volume_chapter_boundaries`.
- Dependencies/integration:
  - Heavy use of `dm-bufio` for page read/new/prefetch/dirty/sync.
  - Consumes geometry/index helpers from `chapter-index.h`, `geometry.h`, `index-page-map` APIs, radix sort, sparse cache, and thread/condvar utilities.
  - Integrates with request pipeline via `struct uds_request`, setting `location`, `old_metadata`, `status`, and re-enqueueing to `STAGE_INDEX`.
- Risks:
  - Concurrency is subtle: correctness depends on paired `smp_mb/rmb/wmb`, zone-local search counters, and the read-thread mutex.
  - `wait_for_pending_searches()` busy-waits with `cond_resched()`; comment already flags a possible `wait_event()` improvement.
  - `search_page()` type-puns `request->old_metadata` to `u16`; ABI/layout assumptions matter.
  - Cache eviction invalidates mappings before waiting for active readers; any missed ordering bug would become use-after-invalidate.
  - Rebuild logic assumes at most one contiguous bad-chapter run plus a single remapped chapter special case.
- Study notes:
  - The cache index stores either a cache-slot number or a queued-read index tagged with `VOLUME_CACHE_QUEUED_FLAG`.
  - Record pages are encoded as heap-ordered binary-search trees, not flat sorted arrays; lookup walks children `2N+1/2N+2`.
  - Newly written index pages are “donated” into cache immediately, making recent chapters hot.

## `sources/bpf-next/drivers/md/dm-vdo/indexer/volume.h`
- Purpose: public interface and data-model definitions for the index volume subsystem.
- Important symbols/config:
  - `enum index_lookup_mode`: normal lookup vs rebuild-optimized lookup.
  - Core structs: `queued_read`, `search_pending_counter`, `cached_page`, `page_cache`, `volume`.
  - `page_cache` exposes fixed metadata (`zone_count`, `indexable_pages`, `cache_slots`, `index`, `cache`, queue state) plus an `atomic64_t clock` for LRU-ish recency.
- Dependencies/integration:
  - Pulls in bufio, geometry, index layout/page-map, radix sorter, sparse cache, thread/condvar support.
  - Exported APIs cover construction/destruction, storage replacement, rebuild discovery, cache-backed searches, chapter write/read/prefetch, and chapter invalidation.
- Risks:
  - `cache_slots` and `index` are `u16`, so callers rely on the `.c` file’s hard limit enforcement.
  - `cached_page.index_page` is only meaningful for index pages; misuse on record pages would be silent.
- Study notes:
  - `volume.cache_size` is accumulated across page cache and optional sparse cache.
  - Reader threads are internal to the volume and coordinated with `read_threads_mutex` plus two condition variables.

## `sources/bpf-next/drivers/md/dm-vdo/int-map.c`
- Purpose: integer-key to pointer map using single-threaded Hopscotch hashing with open addressing and neighborhood-local collision chains.
- Important symbols/config:
  - Tuning constants: `DEFAULT_CAPACITY`, `NEIGHBORHOOD`=255, `MAX_PROBES`=1024, `DEFAULT_LOAD`=75.
  - Core structs: packed `struct bucket` with `first_hop`, `next_hop`, `key`, `value`; `struct int_map`.
  - Hashing: `mix()`, `hash_key()`, `select_bucket()`.
  - Collision handling: `insert_in_hop_list`, `search_hop_list`, `find_empty_bucket`, `move_empty_bucket`, `find_or_make_vacancy`.
  - Growth: `resize_buckets()` rehashes everything into 1.5x capacity.
- Dependencies/integration:
  - Uses VDO alloc/log/assert helpers, `numeric.h` not directly referenced here despite inclusion.
  - Reused elsewhere for bio merge tracking, logical LBN operation tracking, and physical PBN lock tracking.
- Risks:
  - No internal locking; callers must serialize access.
  - `struct bucket` is `__packed`; this saves space but may reduce alignment efficiency.
  - Resize is expensive and latency-spiky; comment explicitly calls that out.
  - `vdo_int_map_put()` rejects `NULL` values, so consumers use presence/absence via non-NULL pointer discipline.
- Study notes:
  - Hop lists are sorted by relative offset, encoded as biased `u8` offsets; no wraparound neighborhoods because extra tail buckets are allocated.
  - `select_bucket()` uses multiply-and-shift scaling instead of modulus.

## `sources/bpf-next/drivers/md/dm-vdo/int-map.h`
- Purpose: opaque API for `u64 -> void *` maps.
- Important symbols/config:
  - Exposes create/free/size/get/put/remove.
  - Documents that insert can trigger growth, but table never shrinks.
- Dependencies/integration:
  - Minimal header, used broadly across the dm-vdo code shown.
- Risks:
  - API contract forbids `NULL` values, which is essential because lookup failure also returns `NULL`.
- Study notes:
  - `put()` supports “update existing or insert” semantics via `update` and optional `old_value_ptr`.

## `sources/bpf-next/drivers/md/dm-vdo/io-submitter.c`
- Purpose: routes bio submission through dedicated work queues, tracks/stats bios, and opportunistically merges adjacent pending data bios before device submission.
- Important symbols/config:
  - `struct bio_queue_data`: per-submission-thread queue, plug, merge map, mutex.
  - `struct io_submitter`: flexible array of `bio_queue_data` plus rotation config.
  - Queue lifecycle hooks: `start_bio_queue`, `finish_bio_queue`, `bio_queue_type`.
  - Submission helpers: `count_all_bios`, `send_bio_to_device`, `vdo_submit_vio`, `submit_data_vio`.
  - Merge path: `get_mergeable_locked`, `map_merged_vio`, `merge_to_prev_tail`, `merge_to_next_head`, `try_bio_map_merge`.
  - Metadata path: `__submit_metadata_vio`, `vdo_submit_metadata_vio_wait`.
- Dependencies/integration:
  - Uses `int_map` as a sector-to-`vio` index keyed by first/last sectors of merged chains.
  - Tied to VDO threading/completion model (`vdo_make_thread`, `vdo_launch_completion_with_priority`, bio zones).
  - Stats update into `vdo->stats`.
- Risks:
  - Merge correctness relies on map updates for both head and tail sectors and on identical priority/direction.
  - `rotation_interval` is stored here but not used in this file; selection policy likely lives elsewhere.
  - Assertion treats `int_map_put` failure during merge bookkeeping as non-fatal; degraded merge behavior is possible under allocation failure.
- Study notes:
  - “Gap fill” and front merge are intentionally handled by `merge_to_next_head()` to preserve ordering compatible with funnel queues.
  - `submit_bio_noacct()` is used for async submission; blocking fallback exists only for early metadata I/O.

## `sources/bpf-next/drivers/md/dm-vdo/io-submitter.h`
- Purpose: public interface for bio-submission infrastructure.
- Important symbols/config:
  - Exported constructors/destructors and submission entry points.
  - Inline wrappers: `vdo_submit_metadata_vio`, `vdo_submit_metadata_vio_with_size`, `vdo_submit_flush_vio`.
- Dependencies/integration:
  - Requires `constants.h` and `types.h` for VDO block sizing and core types.
- Risks:
  - Flush wrapper uses `REQ_OP_WRITE | REQ_PREFLUSH` and leaves a FIXME questioning whether pure `REQ_OP_FLUSH` is preferable.
- Study notes:
  - Metadata submission wrappers derive size from `vio->block_count * VDO_BLOCK_SIZE` unless caller overrides.

## `sources/bpf-next/drivers/md/dm-vdo/logger.c`
- Purpose: kernel logging backend that adds VDO/UDS context such as interrupt state, device instance, and current thread name.
- Important symbols/config:
  - Global level: `vdo_log_level`, `vdo_get_log_level()`.
  - Formatting path: `emit_log_message_to_kernel`, `emit_log_message`, `vdo_log_embedded_message`.
  - Error helpers: `vdo_vlog_strerror`, `__vdo_log_strerror`.
  - Diagnostics: `vdo_log_backtrace`, `vdo_pause_for_logger`.
- Dependencies/integration:
  - Uses kernel `pr_*`/`printk`, scheduler context, and `vdo_get_thread_device_id()`.
  - Error-string rendering depends on `uds_string_error()`.
- Risks:
  - `vdo_get_log_level()` self-heals out-of-range values by rewriting the global; concurrent callers see best-effort behavior only.
  - Logging behavior varies by context; cross-thread log parsing must account for multiple prefixes.
- Study notes:
  - Kernel threads whose names already start with the module prefix are logged as thread-only to avoid redundant prefixes.

## `sources/bpf-next/drivers/md/dm-vdo/logger.h`
- Purpose: logging API/macros for dm-vdo.
- Important symbols/config:
  - Log levels map to kernel `LOGLEVEL_*`; `VDO_LOG_DEFAULT` is info.
  - Prefix macros: `DM_MSG_PREFIX`, `VDO_LOGGING_MODULE_NAME`.
  - Rate-limit macro: `vdo_log_ratelimit`.
  - Convenience macros for debug/info/warn/error/fatal and strerror-logging variants.
- Dependencies/integration:
  - Requires kernel ratelimit/device-mapper headers.
- Risks:
  - Logging functions are documented as preserving caller `errno`, important for error-path use.
- Study notes:
  - `vdo_log_embedded_message()` is the lower-level formatter used by both plain and strerror logging.

## `sources/bpf-next/drivers/md/dm-vdo/logical-zone.c`
- Purpose: manages logical-zone state: per-zone thread affinity, per-LBN operation tracking, flush-generation bookkeeping, drain/resume, and allocation-zone rotation.
- Important symbols/config:
  - Zone init/construction: `initialize_zone`, `vdo_make_logical_zones`, `vdo_free_logical_zones`.
  - Drain/resume: `check_for_drain_complete`, `drain_logical_zone`, `vdo_drain_logical_zones`, `resume_logical_zone`, `vdo_resume_logical_zones`.
  - Flush generation: `update_oldest_active_generation`, `vdo_increment_logical_zone_flush_generation`, `vdo_acquire_flush_generation_lock`, `vdo_release_flush_generation_lock`, `attempt_generation_complete_notification`, `notify_flusher`.
  - Allocation-zone selection: `vdo_get_next_allocation_zone`.
- Dependencies/integration:
  - Uses `int_map` for `lbn_operations`.
  - Hooks into admin/action-manager framework, flusher, data-vio lifecycle, block map zones, and physical zones.
- Risks:
  - Many invariants rely on correct execution on the zone’s thread; `assert_on_zone_thread()` is debug-only.
  - Flush completion notification is asynchronous across flusher and logical-zone threads; stale ordering bugs would be hard to diagnose.
- Study notes:
  - `oldest_active_generation` is written on the logical-zone thread but intentionally read cross-thread.
  - Allocation-zone choice rotates after `ALLOCATIONS_PER_ZONE` allocations, not per I/O.

## `sources/bpf-next/drivers/md/dm-vdo/logical-zone.h`
- Purpose: declares logical-zone data structures and public operations.
- Important symbols/config:
  - `struct logical_zone`: embeds completion, per-zone maps/state, flush-generation fields, active write list, allocation-zone rotation fields, and linked-list pointer to next zone.
  - `struct logical_zones`: owner `vdo`, action manager, flexible array of zones.
- Dependencies/integration:
  - Depends on admin-state, `int_map`, and VDO core types.
- Risks:
  - Several fields are read by foreign threads (`oldest_active_generation`, `notifying`); callers must respect synchronization conventions from the `.c`.
- Study notes:
  - `lbn_operations` is only declared here; semantics of entries live elsewhere.

## `sources/bpf-next/drivers/md/dm-vdo/memory-alloc.c`
- Purpose: tracked allocation layer over `kmalloc`/`vmalloc`, plus thread-level “allocation allowed” tracking and module-wide memory accounting.
- Important symbols/config:
  - Allocation-permission tracking: `allocating_threads`, `allocations_allowed`, `vdo_register_allocating_thread`, `vdo_unregister_allocating_thread`.
  - Memory stats: `memory_stats` with kmalloc/vmalloc bytes/blocks and peak usage.
  - Allocation policy: `use_kmalloc(size <= PAGE_SIZE)`.
  - Main APIs: `vdo_allocate_memory`, `vdo_allocate_memory_nowait`, `vdo_free`, `vdo_reallocate_memory`, `vdo_duplicate_string`, `vdo_get_memory_stats`, `vdo_report_memory_usage`.
- Dependencies/integration:
  - Uses thread registry helpers, logger/assert infrastructure, kernel slab/vmalloc APIs, and `memalloc_noio_save/restore`.
  - Most other files in this subset allocate through these helpers/macros.
- Risks:
  - Vmalloc tracking keeps a linked list and does linear search on free.
  - `remove_vmalloc_block()` logs if pointer is missing, but still proceeds to `vfree()` in caller; mismatch indicates tracking corruption.
  - Allocation paths may sleep/retry for up to about one second; unsuitable for atomic context.
- Study notes:
  - Restricted threads automatically enter `memalloc_noio` scope, preventing reclaim-triggered I/O recursion.
  - Accounting tracks actual allocated size (`ksize`, `PAGE_ALIGN`), not requested size.

## `sources/bpf-next/drivers/md/dm-vdo/memory-alloc.h`
- Purpose: allocation API/macros wrapping tracked allocator.
- Important symbols/config:
  - Generic macros: `vdo_allocate`, `vdo_allocate_extended`.
  - Helpers: `vdo_allocate_cache_aligned`, `vdo_allocate_memory_nowait`, `vdo_reallocate_memory`, `vdo_duplicate_string`, `vdo_free`.
  - Ownership helper: `vdo_forget(ptr)` nulls the source pointer while returning its previous value.
- Dependencies/integration:
  - Uses `size_mul`, `struct_size`, and thread-registry definitions.
- Risks:
  - `vdo_allocate` infers element type from `PTR`; wrong pointer type yields wrong size/alignment silently.
- Study notes:
  - `vdo_forget` is widely used to make transfer/destruction explicit and reduce stale-pointer reuse.

## `sources/bpf-next/drivers/md/dm-vdo/message-stats.c`
- Purpose: formats VDO runtime statistics and configuration into text buffers.
- Important symbols/config:
  - Primitive writers: `write_u64/u32/u8`, `write_bool`, `write_string`, `write_block_count_t`.
  - Structured writers for allocator, journal, packer, slab, block map, hash lock, error, bio, memory, index, and top-level `vdo_statistics`.
  - Entry points: `vdo_write_stats`, `vdo_write_config`.
- Dependencies/integration:
  - Consumes `vdo_fetch_statistics`, `vdo->states.vdo.config`, index configuration enums, and memory/index statistics structs.
- Risks:
  - Output is hand-rolled and JSON-like but not strict JSON: unquoted keys/strings and spacing are custom.
  - Writers decrement `maxlen` based on `scnprintf`; callers must provide adequate buffers, though truncation remains safe.
- Study notes:
  - `write_index_memory()` special-cases some enum values into fractional GB strings (`0.25`, `0.50`, `0.75`).
  - `vdo_write_stats()` allocates a temporary `struct vdo_statistics` instead of writing in place from live state.

## `sources/bpf-next/drivers/md/dm-vdo/message-stats.h`
- Purpose: small public interface for config/stats text rendering.
- Important symbols/config:
  - `vdo_write_config`
  - `vdo_write_stats`
- Dependencies/integration:
  - Depends only on core `types.h`.
- Risks:
  - Buffer ownership/size discipline is entirely caller-managed.
- Study notes:
  - `vdo_write_config()` advances caller-owned `char **buf`, unlike `vdo_write_stats()` which takes a fixed `char *buf`.

## `sources/bpf-next/drivers/md/dm-vdo/murmurhash3.c`
- Purpose: local MurmurHash3 x64 128-bit implementation for hashing arbitrary byte buffers.
- Important symbols/config:
  - `rotl64`, `fmix64`, `murmurhash3_128`.
  - Uses little-endian unaligned load/store helpers.
- Dependencies/integration:
  - Self-contained except for kernel unaligned helpers and the matching header.
- Risks:
  - Output buffer is treated as `u64[2]`; caller must provide at least 16 writable bytes.
  - Algorithm is non-cryptographic; unsuitable for adversarial inputs.
- Study notes:
  - Tail handling uses `fallthrough` switch style and finalizes into two 64-bit words.

## `sources/bpf-next/drivers/md/dm-vdo/murmurhash3.h`
- Purpose: declaration for the 128-bit MurmurHash3 routine.
- Important symbols/config:
  - `void murmurhash3_128(const void *key, int len, u32 seed, void *out);`
- Dependencies/integration:
  - Simple utility header with Linux integer/compiler types.
- Risks:
  - `len` is signed `int`; negative values are nonsensical and not guarded here.
- Study notes:
  - SPDX is LGPL-2.1+, distinct from most surrounding GPL-2.0-only files.

## `sources/bpf-next/drivers/md/dm-vdo/numeric.h`
- Purpose: inline little-endian encode/decode helpers that read/write fields from buffers while advancing an offset cursor.
- Important symbols/config:
  - `decode_/encode_s64_le`, `u64`, `s32`, `u32`, `u16`.
- Dependencies/integration:
  - Uses kernel unaligned helpers; suitable for packed on-disk/on-wire formats.
- Risks:
  - No bounds checking on `buffer` or `offset`; caller must ensure sufficient space.
- Study notes:
  - API pattern is symmetric and cursor-based, useful for compact binary serializers.

## `sources/bpf-next/drivers/md/dm-vdo/packer.c`
- Purpose: collects compressed data fragments from `data_vio`s into packed compressed blocks, writes them as shared compressed blocks, and coordinates cancellation/flush/drain behavior.
- Important symbols/config:
  - Format/version: `COMPRESSED_BLOCK_1_0`, `COMPRESSED_BLOCK_1_0_SIZE`, `vdo_get_compressed_block_fragment`.
  - Bin management: `make_bin`, `insert_in_sorted_list`, `select_bin`, `add_to_bin`, `remove_from_bin`, `write_bin`.
  - Lifecycle: `vdo_make_packer`, `vdo_free_packer`, `vdo_attempt_packing`, `vdo_flush_packer`, `vdo_drain_packer`, `vdo_resume_packer`.
  - Write completion/error path: `compressed_write_end_io`, `finish_compressed_write`, `handle_compressed_write_error`, `release_compressed_write_waiter`.
- Dependencies/integration:
  - Tied to `data_vio` compression state machine, allocation metadata, I/O submission, admin state, and mapping-state encodings.
  - Uses packer-thread affinity and VDO completion system.
- Risks:
  - Correctness relies on tight coordination with `data_vio` compression stages and cancellation rendezvous.
  - Bins are mutated in place and re-sorted by free space; stale `compression.bin/slot` fields would corrupt batching.
  - Single-fragment “compressed block” is intentionally discarded to avoid pointless compressed writes.
- Study notes:
  - Best-fit binning is used; if nothing fits, the fullest bin may be flushed unless that would waste more than abandoning compression.
  - The first uncanceled entry in a bin becomes the “agent” whose scratch/compressed buffer is reused for the whole packed block.

## `sources/bpf-next/drivers/md/dm-vdo/packer.h`
- Purpose: defines compressed-block format and packer public API/types.
- Important symbols/config:
  - `struct compressed_block_header`, `struct compressed_block`.
  - Limits: `DEFAULT_PACKER_BINS`, `VDO_COMPRESSED_BLOCK_DATA_SIZE`, `VDO_MAX_COMPRESSED_FRAGMENT_SIZE`.
  - Data structures: `struct packer_bin`, `struct packer`.
- Dependencies/integration:
  - Pulls in admin-state, encodings, statistics, wait-queue, and core constants/types.
- Risks:
  - Structures are `__packed`; serialized layout must remain stable for on-disk interpretation.
- Study notes:
  - `canceled_bin` is a first-class part of the design, not an error side list.

## `sources/bpf-next/drivers/md/dm-vdo/permassert.c`
- Purpose: assertion failure logger returning a standard failure code.
- Important symbols/config:
  - `vdo_assertion_failed()` logs formatted assertion text plus backtrace, then returns `UDS_ASSERTION_FAILED`.
- Dependencies/integration:
  - Used through macros in `permassert.h`; error code comes from `errors.h`.
- Risks:
  - Assertions are non-fatal in this layer; callers must check returned status or use log-only flavor deliberately.
- Study notes:
  - Message format embeds both the custom message and the failed expression/file/line.

## `sources/bpf-next/drivers/md/dm-vdo/permassert.h`
- Purpose: lightweight assertion framework with must-use semantics.
- Important symbols/config:
  - `vdo_must_use()` hack preserves `__must_check` on assertion expressions.
  - `VDO_ASSERT(expr, ...)` returns status and should be checked.
  - `VDO_ASSERT_LOG_ONLY(expr, ...)` logs on failure without enforcing use.
- Dependencies/integration:
  - Used throughout the subset for debug/invariant checks without crashing.
- Risks:
  - Since assertions return error codes instead of stopping execution, unchecked results can hide invariant violations.
- Study notes:
  - `likely(expr)` keeps fast path cheap.

## `sources/bpf-next/drivers/md/dm-vdo/physical-zone.c`
- Purpose: manages physical zones, per-PBN in-flight lock maps, fixed-size PBN lock pools, and cross-zone block allocation/retry behavior.
- Important symbols/config:
  - Lock typing: `enum pbn_lock_type` implementation table `LOCK_IMPLEMENTATIONS`.
  - Lock APIs: `vdo_is_pbn_read_lock`, `vdo_downgrade_pbn_write_lock`, `vdo_claim_pbn_lock_increment`, provisional-reference helpers.
  - Pool internals: `idle_pbn_lock`, `pbn_lock_pool`, `make_pbn_lock_pool`, `borrow_pbn_lock_from_pool`, `return_pbn_lock_to_pool`.
  - Zone init/lifecycle: `initialize_zone`, `vdo_make_physical_zones`, `vdo_free_physical_zones`.
  - Lock map operations: `vdo_get_physical_zone_pbn_lock`, `vdo_attempt_physical_zone_pbn_lock`, `vdo_release_physical_zone_pbn_lock`.
  - Allocation path: `allocate_and_lock_block`, `continue_allocating`, `retry_allocation`, `vdo_allocate_block_in_zone`.
- Dependencies/integration:
  - Uses `int_map` keyed by PBN, block allocator/scrub waiters, data-vio completion flow, and slab depot allocators.
- Risks:
  - Lock pool is fixed-size (`LOCK_POOL_CAPACITY`); exhaustion is treated as an error path that “should never happen”.
  - `increments_claimed` can exceed `increment_limit` by design; callers must honor boolean claim result.
  - Cross-zone allocation retry mutates callback thread ID and resubmits completion, so thread-affinity assumptions matter.
- Study notes:
  - New allocations immediately acquire a write lock and a provisional reference; that reference is released if the lock ultimately disappears without becoming a real mapping.
  - Lock release removes the map entry only when `holder_count` drops to zero.

## `sources/bpf-next/drivers/md/dm-vdo/physical-zone.h`
- Purpose: physical-zone and PBN-lock declarations.
- Important symbols/config:
  - `enum pbn_lock_type`: read, write, block-map-write.
  - `struct pbn_lock`: implementation pointer, holder count, fragment lock count, provisional-reference flag, increment-limit, claimed-counter.
  - `struct physical_zone` / `struct physical_zones`.
  - Inline helper: `vdo_pbn_lock_has_provisional_reference()`.
- Dependencies/integration:
  - Relies on core `types.h`; implementation details live in `.c`.
- Risks:
  - `fragment_locks` semantics are declared but not exercised in the visible subset; consumers must coordinate elsewhere.
- Study notes:
  - Read-lock increment budgeting is built into the lock object, not external metadata.

## `sources/bpf-next/drivers/md/dm-vdo/priority-table.c`
- Purpose: fixed-range O(1) priority queue using one FIFO bucket per priority plus a 64-bit non-empty bitset.
- Important symbols/config:
  - Hard limit: `MAX_PRIORITY`=63 because search vector is a single `u64`.
  - Internal structs: `bucket`, `priority_table`.
  - APIs: `vdo_make_priority_table`, `vdo_free_priority_table`, `vdo_reset_priority_table`, `vdo_priority_table_enqueue`, `vdo_priority_table_dequeue`, `vdo_priority_table_remove`, `vdo_is_priority_table_empty`.
  - Search optimization: `ilog2(table->search_vector)` finds highest non-empty priority.
- Dependencies/integration:
  - Uses list heads embedded in caller-owned entries; no wrapper allocation.
- Risks:
  - `vdo_reset_priority_table()` unlinks bucket heads from contained entries without walking entries; callers must tolerate entries still linked among themselves but detached from table semantics.
  - Entry removal assumes the entry belongs to this table or at least some compatible bucket/list.
- Study notes:
  - Within a priority, dequeue order is FIFO because enqueue appends to tail and dequeue removes head.

## `sources/bpf-next/drivers/md/dm-vdo/priority-table.h`
- Purpose: public API for the bounded-priority queue.
- Important symbols/config:
  - Declares create/free/reset/enqueue/dequeue/remove/empty-check.
  - Header comments explicitly describe O(1) behavior and embedded-list ownership model.
- Dependencies/integration:
  - Only depends on kernel `list_head`.
- Risks:
  - Max priority bound is enforced at creation/use, but the header leaves the concrete limit to implementation.
- Study notes:
  - Designed for “small non-negative integer priorities”; changing an entry’s priority requires remove + re-enqueue.
