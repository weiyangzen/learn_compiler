## `sources/bpf-next/drivers/md/dm-vdo/block-map.c`
- Purpose: implements VDO’s logical-to-physical block map machinery: leaf-page cache management, radix-tree page load/allocation/writeback, dirty-era scheduling, forest traversal/growth, and data-vio lookup/update entry points.
- Important symbols/configuration: `UNMAPPED_BLOCK_MAP_ENTRY`, `NO_PAGE`, `VDO_INVALID_PBN`, page-state helpers (`is_dirty`, `is_present`, `is_valid`), cache lifecycle (`initialize_info`, `allocate_cache_components`, `vdo_get_page`, `vdo_release_page_completion`), tree lookup/allocation (`vdo_find_block_map_slot`, `load_block_map_page`, `allocate_block_map_page`), mapping update/read (`vdo_get_mapped_block`, `vdo_put_mapped_block`, `vdo_update_block_map_page`), era/flush logic (`dirty_lists`, `update_period`, `write_expired_elements`, `vdo_advance_block_map_era`), and forest management (`make_forest`, `replace_forest`, `vdo_traverse_forest`).
- Dependencies visible here: heavy coupling to `data_vio`, `completion`, `vio`/BIO submission, `int_map`, `wait_queue`, recovery journal reference tracking, admin/action-manager scheduling, and block-map page encoding/validation helpers.
- Integration role: this is the bridge between logical-zone request handling and on-disk metadata persistence. `data_vio` asks it to locate or create the leaf slot for an LBN, later fetches the mapping page, and finally updates the encoded mapping plus recovery-journal lock accounting.
- Risks: correctness depends on strict thread affinity (`assert_on_cache_thread`, zone-thread assertions), intricate page state transitions (`busy`, `write_status`, wait queues, `PS_*`), and dual dirty-aging systems (cache-page eras by journal sequence number, tree-page generations by flush epochs). Error paths commonly force read-only mode; subtle count underflow/overflow assertions (`dirty_page_counts`, generation range) are safety-critical.
- Study notes: trace two core paths separately: `vdo_find_block_map_slot` for tree descent/allocation, and `vdo_get_page`/`vdo_request_page_write` for leaf-page cache behavior. Also distinguish cache pages (`page_info`) from in-memory interior/leaf tree pages (`tree_page`); they use different dirty queues and write orchestration.

## `sources/bpf-next/drivers/md/dm-vdo/block-map.h`
- Purpose: declares block-map public API and the core in-memory metadata structures used by the block-map cache, tree pages, zones, and forest.
- Important symbols/configuration: `BLOCK_MAP_VIO_POOL_SIZE`, `enum vdo_page_buffer_state`, `enum vdo_page_write_status`, `struct page_info`, `struct vdo_page_completion`, `struct tree_page`, `struct dirty_lists`, `struct block_map_zone`, `struct block_map`, and helper `vdo_convert_maximum_age()`.
- Dependencies visible here: `admin-state`, `completion`, `encodings`, `int-map`, `statistics`, `vio`, `wait-queue`, plus numeric/types headers for fixed-size metadata fields.
- Integration role: defines the contracts used by `data-vio` and other VDO subsystems to fetch/update mapping pages, traverse the forest, manage growth/drain/resume, and aggregate cache statistics.
- Risks: several structures are concurrency-sensitive despite limited locking; comments establish a single-thread-per-zone model, so misuse from the wrong thread is a design error. Layout details like `__packed`, `__counted_by(zone_count)`, and fixed-size arrays are ABI/tooling-relevant and likely relied on by low-level code.
- Study notes: read the file comments carefully first; they explain the intended threading model better than the call sites do. The distinction between cache leaf pages (`page_info`) and tree pages (`tree_page`) is central to understanding `block-map.c`.

## `sources/bpf-next/drivers/md/dm-vdo/completion.c`
- Purpose: implements the generic VDO completion engine for cross-thread asynchronous state machines.
- Important symbols/configuration: `vdo_initialize_completion`, `vdo_set_completion_result`, `vdo_launch_completion_with_priority`, `vdo_finish_completion`, `vdo_enqueue_completion`, and `vdo_requeue_completion_if_needed`.
- Dependencies visible here: `vdo` thread configuration and queueing, `vio`/completion typing, `status-codes`, and assertion/logging helpers.
- Integration role: this is the execution substrate for the rest of the code shown. `block-map` and `data-vio` both build long callback chains on top of these primitives, relying on callback-thread IDs and optional `requeue` to avoid stack growth.
- Risks: completion fields are intentionally thread-local except when handed off via queueing; calling code must not inspect or mutate them from arbitrary threads. `vdo_set_completion_result` preserves the first error, so later failures may be masked by design.
- Study notes: the key mental model is “prepare -> launch/requeue -> run callback or error handler -> possibly finish”. The `requeue` flag is not just scheduling polish; it is used to prevent deep same-thread callback recursion.

## `sources/bpf-next/drivers/md/dm-vdo/completion.h`
- Purpose: exposes the inline completion API used throughout VDO and defines the common control-flow helpers around callbacks, error propagation, and requeueing.
- Important symbols/configuration: `vdo_run_completion`, `vdo_reset_completion`, `vdo_launch_completion`, `vdo_continue_completion`, `vdo_fail_completion`, `vdo_assert_completion_type`, `vdo_set_completion_callback`, `vdo_prepare_completion`, and `vdo_prepare_completion_for_requeue`.
- Dependencies visible here: `status-codes`, `types`, and assertion support; it expects `struct vdo_completion` shape from other headers.
- Integration role: almost every async path in the provided files uses these inline helpers instead of touching completion fields directly.
- Risks: `vdo_run_completion` assumes the caller is already on the correct thread; misuse bypasses the scheduler’s safety model. `vdo_reset_completion` intentionally preserves type/vdo/parent, so reusers must understand what state is and is not cleared.
- Study notes: this header is small but foundational; understanding these helpers makes the callback-heavy code in `block-map.c` and `data-vio.c` much easier to follow.

## `sources/bpf-next/drivers/md/dm-vdo/constants.h`
- Purpose: centralizes compile-time constants for block-map geometry, journal sizing, slab limits, queue defaults, and physical block sizing.
- Important symbols/configuration: `VDO_BLOCK_MAP_ENTRIES_PER_PAGE = 812`, `VDO_BLOCK_MAP_TREE_HEIGHT = 5`, `DEFAULT_VDO_BLOCK_MAP_TREE_ROOT_COUNT = 60`, `VDO_LOCK_MAP_CAPACITY = 10000`, `VDO_BLOCK_SIZE = 4096`, `VDO_ZERO_BLOCK = 0`, and various thread/zone/slab maxima.
- Dependencies visible here: Linux block-layer sector sizing via `blkdev.h`, plus VDO numeric types.
- Integration role: these constants shape the forest math, cache page sizing, LBN/PBN calculations, and resource-pool limits seen elsewhere.
- Risks: block-map layout constants are structural; changing them would affect on-disk interpretation, page indexing, and bounds assumptions throughout the implementation.
- Study notes: for the files shown, the most relevant constants are block size, entries-per-page, tree height/root count, and lock-map capacity.

## `sources/bpf-next/drivers/md/dm-vdo/cpu.h`
- Purpose: provides tiny CPU-cache prefetch helpers for single-address and range prefetching.
- Important symbols/configuration: `uds_prefetch_address()` and `uds_prefetch_range()`, using `__builtin_prefetch` and `L1_CACHE_BYTES`.
- Dependencies visible here: Linux cache-line sizing; no VDO-specific runtime state.
- Integration role: standalone micro-optimization utility; no direct use is shown in the provided subset, but it is relevant to low-level hot-path tuning.
- Risks: prefetch only happens when `for_write` is compile-time constant; with no optimization the helper intentionally becomes inert. Range logic assumes cache-line stepping and tolerates invalid addresses by design.
- Study notes: this file is simple; its main value is documenting the project’s preferred prefetch wrapper pattern.

## `sources/bpf-next/drivers/md/dm-vdo/data-vio.c`
- Purpose: implements pooled request objects for user bios and drives the main read/write/discard pipeline, including logical locking, compression/dedupe preparation, allocation, data IO, metadata updates, and cleanup/recycling.
- Important symbols/configuration: data-vio pool machinery (`struct limiter`, `struct data_vio_pool`, `make_data_vio_pool`, `vdo_launch_bio`, `process_release_callback`), logical-lock entry (`attempt_logical_block_lock`), request launch/reset (`launch_bio`, `launch_data_vio`), read path (`read_block`, `complete_read`, `complete_zero_read`), write path (`allocate_block`, `acknowledge_write_callback`, `write_data_vio`, `update_metadata_for_data_vio_write`, `journal_remapping`, `update_block_map`), compression state machine (`advance_data_vio_compression_stage`, `cancel_data_vio_compression`, `launch_compress_data_vio`), and cleanup (`complete_data_vio`, `perform_cleanup_stage`).
- Dependencies visible here: `block-map`, `logical-zone`, `physical-zone`, recovery journal, packer/dedupe/hash subsystems, LZ4, BIO helpers, funnel queueing, and completion/thread routing.
- Integration role: this is the orchestrator for external IO. It acquires logical ownership of an LBN, asks `block-map` to find/fetch the mapping, submits data IO, records journal/reference-count changes, and finally releases all locks/resources back to the pool.
- Risks: highly stateful and cross-thread. Correctness depends on careful lock transfer (`lbn_operations`, wait queues), atomic compression-status transitions, and synchronized rendezvous between increment/decrement reference-count completions. Partial discard/write handling adds extra branches where acknowledged bios and remaining internal work diverge.
- Study notes: separate the code into three layers when reading: pool/resource management, logical request state machine, and data/metadata IO callbacks. The write flow is especially easier to follow from `continue_data_vio_with_block_map_slot()` forward.

## `sources/bpf-next/drivers/md/dm-vdo/data-vio.h`
- Purpose: declares the `data_vio` object model, async operation enums, per-request lock/allocation/compression state, and many thread-routing helper inlines.
- Important symbols/configuration: `enum async_operation_number`, `struct lbn_lock`, `struct block_map_tree_slot`, `struct tree_lock`, `struct zoned_pbn`, compression enums/state, `struct allocation`, `struct reference_updater`, and the large `struct data_vio`. Inline launch/assert helpers cover logical, hash, allocated, duplicate, mapped, new-mapped, journal, packer, CPU, bio, and bio-ack threads.
- Dependencies visible here: `block-map`, `completion`, `constants`, `dedupe`, `logical-zone`, `physical-zone`, `vio`, `wait-queue`, and VDO core state.
- Integration role: this header is the contract tying together all subsystems that participate in a request’s lifecycle. The thread-specific helper inlines are especially important because the implementation routes the same `vdo_completion` through many zones.
- Risks: `struct data_vio` contains many bitfields and partially persistent fields; reuse semantics are subtle because some fields are reset on relaunch and others are intentionally retained. Helper inlines embed thread-affinity assumptions directly into the API surface.
- Study notes: start with the struct layout and comment blocks before reading `data-vio.c`. The inline callback setters are effectively a map of the request pipeline’s execution domains.
