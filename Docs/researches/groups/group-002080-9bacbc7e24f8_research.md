## `sources/bpf-next/drivers/md/dm-linear.c`
- Purpose: minimal device-mapper target that remaps a logical range onto one backing device plus fixed sector offset; `struct linear_c` holds `dm_dev *dev` and `sector_t start`.
- Important symbols: `linear_ctr()` parses `<dev_path> <offset>`, acquires the device, and advertises flush/discard/secure-erase/write-zeroes support; `linear_map_sector()` and `linear_map()` do the actual sector translation; `linear_status()` emits table/IMA state.
- Dependencies/integration: built on `dm_target` callbacks, `bio_set_dev()`, `dm_target_offset()`, and optional zoned/DAX hooks (`linear_report_zones`, `linear_dax_*`); `linear_prepare_ioctl()` only forwards ioctls when the mapped target exactly covers the whole underlying device.
- Risks/study notes: logic is intentionally tiny, so correctness hinges on offset arithmetic and exact-size ioctl forwarding; good starting file for understanding how DM targets wire ctor/dtr/map/status and optional feature callbacks.

## `sources/bpf-next/drivers/md/dm-log-userspace-base.c`
- Purpose: implements the `"userspace"` dirty log type, delegating mirror/cluster dirty-region state to a userspace log server via `dm_consult_userspace()`.
- Important symbols: `struct log_c` tracks target/log device, ctor argv string, region geometry, UUID/LUID identity, batched mark/clear lists, `in_sync_hint`, optional integrated-flush workqueue, and a mempool of `dm_dirty_log_flush_entry`; `userspace_ctr()` negotiates with userspace (`DM_ULOG_CTR`, `DM_ULOG_GET_REGION_SIZE`) and optionally binds a returned log device.
- Behavior/integration: dirty-log callbacks map almost 1:1 to protocol requests (`IS_CLEAN`, `IN_SYNC`, `GET_RESYNC_WORK`, `SET_REGION_SYNC`, `STATUS_*`); `userspace_flush()` batches mark/clear operations, optionally combines mark payloads with `DM_ULOG_FLUSH`, and signals `dm_table_event()` on failures.
- Risks/study notes: resilience is protocol-centric, not storage-centric. `userspace_do_request()` loops forever on `-ESRCH` until the daemon reconnects, so failure semantics depend heavily on external userspace behavior. Concurrency centers on `flush_lock`, delayed flush scheduling, and careful freeing of mempool entries after grouped sends.

## `sources/bpf-next/drivers/md/dm-log-userspace-transfer.c`
- Purpose: transport layer between kernel DM log code and userspace server using connector/netlink messages.
- Important symbols: global preallocated `cn_msg`/`dm_ulog_request` buffers (`DM_ULOG_PREALLOCED_SIZE`), `dm_ulog_lock` to serialize sends, `receiving_pkg` stack objects queued in `receiving_list`, `dm_ulog_sendto_server()`, `fill_pkg()`, `cn_ulog_callback()`, and `dm_consult_userspace()`.
- Dependencies/integration: depends on connector callbacks (`cn_add_callback`, `cn_netlink_send`), `dm-log-userspace.h` request ABI, completions, and retry timeout logic. `dm_consult_userspace()` is the only exposed RPC-like API used by the base file.
- Risks/study notes: transport is explicitly unreliable. Requests resend on timeout or `-EAGAIN`, and the matching key is a monotonically incremented `seq`. Payload size is capped by the static buffer; oversize requests fail with `-EINVAL`. Stack-backed wait entries plus global list/completion matching are subtle and worth tracing carefully.

## `sources/bpf-next/drivers/md/dm-log-userspace-transfer.h`
- Purpose: small internal header exposing the userspace-log transport API and message prefix.
- Important symbols: `dm_ulog_tfr_init()`, `dm_ulog_tfr_exit()`, `dm_consult_userspace(...)`; `DM_MSG_PREFIX` tags logging.
- Dependencies/integration: included by the userspace dirty-log implementation; relies on `uint64_t`/`size_t` types coming from kernel headers already included by users.
- Risks/study notes: the interface is narrow but ABI-sensitive because callers pass raw request codes and byte payloads; understanding correctness requires reading both this header and the transfer `.c` implementation together.

## `sources/bpf-next/drivers/md/dm-log-writes.c`
- Purpose: DM target `"log-writes"` that mirrors write ordering into a separate log device for replay/consistency analysis, including flush/FUA/discard and user-injected marks.
- Important symbols: on-disk ABI is `log_write_super` plus per-entry `log_write_entry`; runtime state in `struct log_writes_c`; deferred log objects in `struct pending_block`; worker thread `log_writes_kthread()` serializes log writes and periodic super updates.
- Behavior/integration: `log_writes_map()` clones write payloads into private pages before remapping to the real device, tracks flush/FUA/discard/meta flags, and `normal_end_io()` moves completed writes into either `unflushed_blocks` or `logging_blocks`; message `"mark <data>"` injects metadata-only entries.
- Risks/study notes: correctness depends on preserving completion order rather than submission order, which explains the split between unflushed/logging queues and the special treatment of flush/FUA. Memory pressure or log-device write failures permanently disable logging. DAX passthrough exists, but the real complexity is around page copying, sector accounting, and thread/waitqueue shutdown.

## `sources/bpf-next/drivers/md/dm-log.c`
- Purpose: core dirty-region-log framework plus built-in `"core"` and `"disk"` log types used by mirrored DM targets.
- Important symbols: registration list `_log_types`, `dm_dirty_log_create()/destroy()`, and shared `struct log_c` containing region geometry, clean/sync/recovering bitsets, sync mode, and optional disk-log metadata (`log_dev`, header buffer, `dm_io_request`).
- Behavior/integration: `get_type()` supports module autoload naming like `dm-log-<type>` with dash truncation fallback; `create_log_context()` allocates bitsets and, for disk logs, persistent header/bitmap IO state; core callbacks maintain in-memory bitsets, while disk callbacks persist them via `dm_io()` and flush ordering.
- Risks/study notes: the code mixes volatile clean/sync state and persistent recovery metadata, so study `touched_cleaned/touched_dirtied/flush_failed` carefully. Disk failure handling intentionally degrades to “assume out-of-sync” and emits table events. Bitset operations and region-size validation are the conceptual core.

## `sources/bpf-next/drivers/md/dm-mpath.c`
- Purpose: full DM multipath target implementing path-group selection, path failure/reinstatement, queue-if-no-path, optional SCSI device-handler activation, and both bio-based and request-based mapping.
- Important symbols: `struct pgpath`, `struct priority_group`, `struct multipath`, `struct dm_mpath_io`; state flags like `MPATHF_QUEUE_IO`, `MPATHF_QUEUE_IF_NO_PATH`, `MPATHF_PG_INIT_REQUIRED`; parser helpers for features, hardware handlers, selectors, PGs, and paths.
- Behavior/integration: selection flows through `choose_pgpath()` and selector callbacks from `dm-path-selector`; request-based I/O uses `multipath_clone_and_map()`, bio-based uses `multipath_map_bio()` and queued bio replay; failure handling routes through `fail_path()`, `reinstate_path()`, `pg_init_done()`, and timed `queue_if_no_path_timeout_secs`.
- Risks/study notes: this file is concurrency-heavy: multiple workqueues, timers, waitqueues, lock-protected flags, delayed PG switching during probing, and split logic for rq vs bio mode. Good study path is parse/construct first, then mapping path, then failover/recovery path, then admin/message/ioctl/status paths.

## `sources/bpf-next/drivers/md/dm-mpath.h`
- Purpose: shared multipath header defining the path object seen by path selectors and hardware-handler completion API.
- Important symbols: `struct dm_path { struct dm_dev *dev; void *pscontext; }` and `dm_pg_init_complete()` declaration.
- Dependencies/integration: included by selector infrastructure; `pscontext` is reserved for selector-private per-path data.
- Risks/study notes: tiny file, but it defines the contract boundary between multipath core and selector modules, so the minimalism is intentional.

## `sources/bpf-next/drivers/md/dm-path-selector.c`
- Purpose: registry/loader for path selector modules used by `dm-mpath`.
- Important symbols: internal wrapper `struct ps_internal`, global `_path_selectors` list, `_ps_lock` RW semaphore, `dm_get_path_selector()`, `dm_put_path_selector()`, `dm_register_path_selector()`, `dm_unregister_path_selector()`.
- Dependencies/integration: autoloads selectors with `request_module("dm-%s", name)`; selector lifetime is module-refcounted with `try_module_get()/module_put()`.
- Risks/study notes: straightforward infrastructure code. Key thing to notice is that the public `path_selector_type` is copied into an internal node at registration, so unregister frees the wrapper rather than caller-owned storage.

## `sources/bpf-next/drivers/md/dm-path-selector.h`
- Purpose: public selector API for multipath path-selection plugins.
- Important symbols: `struct path_selector`, `struct path_selector_type`, `DM_PS_USE_HR_TIMER`, and callback table for constructor/destructor, path add/select/fail/reinstate, status, and optional start/end I/O accounting hooks.
- Dependencies/integration: consumed by `dm-mpath.c`; `status()` must serve both table and info formats; `start_io/end_io` integrate with high-resolution timing when requested.
- Risks/study notes: this header defines the extension ABI. When reading selector implementations elsewhere, map them back to these callbacks and the `table_args/info_args/features` metadata here.

## `sources/bpf-next/drivers/md/dm-pcache/Kconfig`
- Purpose: Kconfig entry for experimental persistent-memory-backed DM cache target `DM_PCACHE`.
- Important symbols/config: `tristate`, depends on `BLK_DEV_DM` and `DEV_DAX`; help text frames the feature as DAX-backed persistent cache in front of normal block devices.
- Dependencies/integration: compile-time gate for all `dm-pcache` objects.
- Risks/study notes: “Experimental” is explicit. The hard `DEV_DAX` dependency matches the implementation’s assumption that the cache device is directly DAX-mappable.

## `sources/bpf-next/drivers/md/dm-pcache/Makefile`
- Purpose: build manifest for the `dm-pcache` module.
- Important symbols/config: `dm-pcache-y := dm_pcache.o cache_dev.o segment.o backing_dev.o cache.o cache_gc.o cache_writeback.o cache_segment.o cache_key.o cache_req.o`; `obj-$(CONFIG_DM_PCACHE) += dm-pcache.o`.
- Dependencies/integration: confirms module composition and which subsystems exist in this subset: device mapping, cache metadata, GC, writeback, segments, and request handling.
- Risks/study notes: useful as the top-level index for navigating the pcache implementation; also shows that several referenced files are outside the prompt subset (`dm_pcache.c`, `segment.c`, `cache_segment.c`, `cache_writeback.c`).

## `sources/bpf-next/drivers/md/dm-pcache/backing_dev.c`
- Purpose: backing-device I/O engine for pcache, wrapping bios, mempools, and async work to read/write the slow/origin device.
- Important symbols: slab-backed pools `backing_req_cache` and `backing_bvec_cache`; lifecycle `backing_dev_start()/stop()`; request object `pcache_backing_dev_req`; async submit/completion workers `req_submit_fn()` and `req_complete_fn()`.
- Behavior/integration: supports two request types: cloned upper bio requests (`BACKING_DEV_REQ_TYPE_REQ`) and kmem-backed bios (`BACKING_DEV_REQ_TYPE_KMEM`); `backing_dev_req_create()/init()/submit()` are the main construction path used by higher cache layers.
- Risks/study notes: inflight accounting/waitqueue semantics are central to shutdown safety. `bio_map()` handles both linear and vmalloc memory, which matters because cache metadata and pmem buffers may be vmalloc-backed. Completion always routes through pcache workqueue, not bio end-io callers directly.

## `sources/bpf-next/drivers/md/dm-pcache/backing_dev.h`
- Purpose: interface and data structures for pcache backing-device requests.
- Important symbols: `struct pcache_backing_dev_req`, `struct pcache_backing_dev`, `struct pcache_backing_dev_req_opts`, request-type constants, inline `backing_dev_req_coalesced_max_len()`.
- Dependencies/integration: ties together `bio`, pcache requests, worklists, mempools, and the backing device’s `dm_dev`; the inline helper checks vmalloc page-map continuity for request coalescing.
- Risks/study notes: the request union is a key design point: one path retains an upper request reference, the other owns explicit bvec storage. Study ownership rules alongside `backing_dev_req_end()` in the `.c` file.

## `sources/bpf-next/drivers/md/dm-pcache/cache.c`
- Purpose: high-level pcache cache lifecycle and durable cache-control metadata management.
- Important symbols: global `key_cache`; persistent metadata helpers `cache_info_write()`, `cache_info_init()`, `cache_pos_encode()/decode()`; startup path `pcache_cache_start()`; teardown `pcache_cache_stop()`.
- Behavior/integration: initializes segment array/bitmap, cache info, head/tail positions, request-key trees, replay, writeback, and GC scheduling. Metadata is persisted using sequence+CRC journals over `PCACHE_META_INDEX_MAX` slots and flushed with `memcpy_flushcache()` + `pmem_wmb()`.
- Risks/study notes: persistence model is append/update-on-pmem, not block-IO journaling. Versioning is implicit through latest-seq lookup, so replay correctness depends on CRC and sequence monotonicity. Good study order: `cache_info_init`, `cache_tail_init`, `cache_segs_init`, then request-key initialization and replay.

## `sources/bpf-next/drivers/md/dm-pcache/cache.h`
- Purpose: central pcache cache data model and inline utility header.
- Important symbols/config: cache geometry constants (`PCACHE_CACHE_SUBTREE_SIZE`, segment/kset sizes), persistent structs (`pcache_cache_info`, `pcache_cache_pos_onmedia`, `pcache_cache_kset_onmedia`), runtime structs (`pcache_cache`, `pcache_cache_segment`, `pcache_cache_key`, `pcache_cache_tree`), and many inline helpers for CRCs, tail encoding, key slicing, subtree/kset lookup, cache mode/gc percent handling.
- Dependencies/integration: almost every pcache `.c` file depends on this header. It codifies the on-media ABI for cache info, tails, keys, and control segments.
- Risks/study notes: this is the best map of the subsystem. Pay attention to generation-based invalidation (`cache_key_invalid()`), per-subtree RB trees, per-kset persistence, and the split between request-key tree and writeback/gc state.

## `sources/bpf-next/drivers/md/dm-pcache/cache_dev.c`
- Purpose: initializes and validates the persistent-memory cache device, maps it into kernel virtual address space, and manages free segment IDs.
- Important symbols: DAX mapping path `cache_dev_dax_init()`, fallback `build_vmap()`, superblock helpers `sb_read()/sb_write()/sb_init()/sb_validate()`, and allocator `cache_dev_get_empty_segment_id()`.
- Behavior/integration: requires the cache device to be DAX-capable and at least `PCACHE_CACHE_DEV_SIZE_MIN`; first boot formats the superblock and zeroes cache-info/control regions; runtime keeps a segment bitmap protected by `seg_lock`.
- Risks/study notes: endianness is a persistent format constraint via `PCACHE_SB_F_BIGENDIAN`. The direct-access path assumes PFN validity; otherwise it falls back to building a `vmap()` of pages. This file is where pcache’s pmem assumptions are most explicit.

## `sources/bpf-next/drivers/md/dm-pcache/cache_dev.h`
- Purpose: constants and structures for pcache cache-device layout and superblock.
- Important symbols/config: persistent layout offsets/sizes (`PCACHE_SB_OFF`, `PCACHE_CACHE_INFO_OFF`, `PCACHE_CACHE_CTRL_OFF`, `PCACHE_SEGMENTS_OFF`), device minima, segment size, accessor macros like `CACHE_DEV_SB()` and `CACHE_DEV_SEGMENT()`, `struct pcache_sb`, `struct pcache_cache_dev`.
- Dependencies/integration: shared by cache-device init and the broader cache layer; exposes the on-media address map used throughout the subsystem.
- Risks/study notes: this header effectively documents the pcache disk format root. Any layout change here is ABI-breaking for existing formatted cache devices.

## `sources/bpf-next/drivers/md/dm-pcache/cache_gc.c`
- Purpose: garbage-collection worker that advances the persisted key tail and releases cache-segment references once old keysets are safely behind the dirty tail.
- Important symbols: `need_gc()`, `last_kset_gc()`, `pcache_cache_gc_fn()`, and `cache_key_gc()` (currently just `cache_seg_put()`).
- Behavior/integration: GC reads on-media ksets from the current key tail, validates `magic` and CRC, checks used-segment percentage against configurable threshold, then either advances within a segment or follows a `PCACHE_KSET_FLAGS_LAST` link to the next segment and clears the old segment bit.
- Risks/study notes: GC correctness depends on the relationship between `dirty_tail` and `key_tail`; it intentionally stops if corruption is detected and permanently increments `gc_errors` to prevent retrying partial GC. This is conservative but means metadata corruption can halt reclamation.

## `sources/bpf-next/drivers/md/dm-pcache/cache_key.c`
- Purpose: cache-key object management, RB-tree insertion/fixup, kset persistence, replay, cleanup of invalidated keys, and tree initialization.
- Important symbols: `cache_key_alloc/get/put`, `cache_key_insert()`, overlap-fixup helpers, `cache_kset_close()`, delayed `kset_flush_fn()`, `cache_replay()`, `cache_tree_init()/exit()`.
- Behavior/integration: keys are stored in per-subtree RB trees and also serialized into pmem ksets. Insert logic rewrites/deletes overlapping keys to keep non-overlapping logical coverage. Replay restores keys from persisted ksets and rebuilds `seg_map`/refcounts.
- Risks/study notes: this is one of the densest pcache files. The important invariant is that logical key ranges in a subtree stay normalized after inserts, including placeholder “empty” keys for read misses. Replay and cleanup both depend on generation-based invalidation.

## `sources/bpf-next/drivers/md/dm-pcache/cache_req.c`
- Purpose: request-path logic for pcache reads, writes, cache misses, cache-data allocation, and flush handling.
- Important symbols: `cache_data_alloc()`, `cache_copy_from_req_bio()`, `cache_copy_to_req_bio()`, miss-read completion `miss_read_end_req()`, read-walk callbacks (`read_before`, `read_overlap_*`, `read_walk_finally`), `cache_read()`, `cache_write()`, and `pcache_cache_handle_req()`.
- Behavior/integration: reads walk the RB-tree and satisfy hits directly from cached segments while turning misses into backing-device reads, optionally inserting placeholder keys; writes allocate cache space, copy bio data into cache segments, normalize overlaps, and append persistent key metadata; flush requests close all ksets.
- Risks/study notes: the most subtle behavior is placeholder empty keys for miss reads, which avoid duplicate concurrent fills but require careful overwrite/delete handling. Another key detail is per-CPU data-head allocation for cache write placement and the “re-search” loop when invalid/overlapping keys mutate the tree during traversal.
