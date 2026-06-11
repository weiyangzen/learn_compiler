## `sources/bpf-next/drivers/md/dm-rq.c`
- Purpose: request-based device-mapper I/O path on top of `blk-mq`; owns request cloning, completion, requeue, stats accounting, and tag-set/queue setup.
- Important symbols: `struct dm_rq_target_io` is the per-request PDU carrying `md`, target pointer, original/clone requests, `map_info`, error state, completion byte count, and stats fields. `dm_mq_init_request_queue()` allocates/configures `blk_mq_tag_set`; `dm_mq_queue_rq()` is the main dispatch entry; `map_request()` drives target `clone_and_map_rq()` results.
- Completion flow: cloned bio partial completion uses `end_clone_bio()`, clone request completion uses `end_clone_request()`, and final policy is centralized in `dm_done()` with target `rq_end_io()` hooks and `DM_ENDIO_*` handling. Unmapped failures go through `dm_kill_unmapped_request()`.
- Configuration: module params `reserved_rq_based_ios`, `use_blk_mq` (compat-only), `dm_mq_nr_hw_queues`, `dm_mq_queue_depth`; helper getters clamp values via `__dm_get_module_param`.
- Dependencies/integration: depends on `dm-core.h`, `dm-rq.h`, blk-mq APIs, and target methods `clone_and_map_rq`, `release_clone_rq`, `rq_end_io`, `busy`. Uses `dm_stats_account_io()` on start/end and `dm_get`/`dm_put` to pin `mapped_device` across in-flight requests.
- Risks/study notes: ordering is subtle: original request completion must not race ahead of clone release; requeue paths must undo clone prep and stats/reference accounting correctly; `init_tio_pdu` changes `map_info` initialization semantics for immutable targets with per-I/O private data.

## `sources/bpf-next/drivers/md/dm-rq.h`
- Purpose: internal request-based DM declarations shared by core request-path code and sysfs glue.
- Important symbols: `struct dm_rq_clone_bio_info` embeds cloned `bio` plus back-pointers to original bio and `dm_rq_target_io`; comments explain `front_pad` layout dependency in bioset allocation.
- Exposed API: queue lifecycle (`dm_start_queue`, `dm_stop_queue`), blk-mq setup/teardown (`dm_mq_init_request_queue`, `dm_mq_cleanup_mapped_device`), requeue kick helper, reserved-IO getter, and deprecated sysfs attr handlers for `rq_based_seq_io_merge_deadline`.
- Dependencies/integration: pulls in `<linux/bio.h>`, `<linux/kthread.h>`, and `dm-stats.h`; referenced by `dm-rq.c` and `dm-sysfs.c`.
- Risks/study notes: this header is intentionally narrow; the layout contract for embedded cloned bios is ABI-relevant inside DM’s bioset allocation scheme.

## `sources/bpf-next/drivers/md/dm-snap-persistent.c`
- Purpose: persistent snapshot exception store implementation backed by on-disk metadata on the COW device.
- Important symbols: on-disk ABI is `struct disk_header` (`magic`, `valid`, `version`, `chunk_size`) plus `struct disk_exception { old_chunk, new_chunk }`, all little-endian and `__packed`; in-memory state lives in `struct pstore`.
- Metadata layout: chunk 0 is the header; subsequent metadata areas are interleaved with data chunks. `area_location()` and `skip_metadata()` encode that geometry; `insert_exceptions()` uses `new_chunk == 0` as end-of-metadata sentinel.
- I/O path: `chunk_io()` issues chunk-aligned reads/writes via `dm_io`; metadata writes are bounced through `metadata_wq` to avoid `submit_bio_noacct` recursion. `read_header()` can override supplied chunk size from disk metadata and reinitialize buffers.
- Integration role: registers two exception-store types, `"persistent"` and legacy `"P"`, both wiring `ctr/dtr/read_metadata/prepare_exception/commit_exception/prepare_merge/commit_merge/drop_snapshot/usage/status`.
- Correctness/risk points: version is fixed at `SNAPSHOT_DISK_VERSION 1` with no compatibility layer; invalid header or bad chunk size aborts load; commit batching relies on `pending_count` and callback arrays; merge bookkeeping intentionally allows `next_free` to be approximate after merge begins.
- Study notes: this file is the concrete persistence backend that `dm-snap.c` calls through `store->type`; merge support is fully implemented here, unlike the transient store.

## `sources/bpf-next/drivers/md/dm-snap-transient.c`
- Purpose: non-persistent snapshot exception store; keeps only an allocation cursor and never persists metadata.
- Important symbols: `struct transient_c { sector_t next_free; }`; `transient_prepare_exception()` allocates from free space on the COW device by chunk-sized sector increments.
- Integration role: registers `"transient"` and legacy `"N"` exception-store types with only `ctr/dtr/read_metadata/prepare_exception/commit_exception/usage/status`.
- Behavior: `read_metadata()` is a no-op; `commit_exception()` immediately invokes callback success/failure using the passed `valid` flag; `metadata_sectors` is always zero in `transient_usage()`.
- Dependencies: uses `dm-exception-store.h`, `dm_snap_cow()`, `get_dev_size()`, and basic allocation helpers.
- Risks/study notes: no merge support hooks are provided, so snapshot-merge depends on store-type checks elsewhere; failure path returns `-1` on ENOSPC rather than a more specific errno.

## `sources/bpf-next/drivers/md/dm-snap.c`
- Purpose: core snapshot/origin/snapshot-merge target implementation, including exception tracking, COW orchestration, merge state machine, and registration of three DM target types.
- Important symbols: `struct dm_snapshot` is the main runtime state with origin/cow devices, exception tables (`pending`, `complete`), kcopyd client, merge flags, throttling state, and tracked-chunk hash for read/write conflict control. `struct dm_snap_pending_exception` tracks one in-flight exception and queued bios. `struct origin` / `struct dm_origin` index snapshots and origin targets globally.
- Mapping flow: `snapshot_map()` handles live snapshot I/O, remapping reads/writes via completed or pending exceptions, optimizing full-chunk writes with `start_full_bio()`, and optionally translating discard into zeroing or passdown. `origin_map()` is linear but triggers exception creation across attached snapshots via `do_origin()` / `__origin_write()`. `snapshot_merge_map()` combines snapshot semantics with merge-time deferral of overlapping writes.
- Exception lifecycle: pending exceptions are inserted in a hash table, allocated through store `prepare_exception()`, copied via kcopyd, then committed to metadata through `commit_exception()`. Completion ordering is serialized using `exception_sequence` and `out_of_order_tree`.
- Merge path: `start_merge()`/`stop_merge()` control the merge loop; `snapshot_merge_next_chunks()` asks the store for the next linear run, ensures other snapshots have reallocated overlapping chunks, waits for conflicting tracked I/O to drain, copies from COW back to origin, then `commit_merge()` and prunes in-memory exceptions.
- Configuration/dependencies: module param `snapshot_cow_threshold` bounds concurrent COW copies; uses `dm-kcopyd`, exception-store backends, target registration, global origin hash tables, and `ti->per_io_data_size` for tracked-chunk metadata.
- Risks: concurrency is the dominant complexity. Locks mix `_origins_lock`, per-snapshot `rwsem`, exception-table slot spinlocks, `tracked_chunk_lock`, and kcopyd callback single-thread assumptions. Snapshot handover between tables sharing a COW device is validation-heavy and easy to break. Merge correctness depends on reverse-order exception removal and queued-bio release timing.
- Study notes: this is the integration hub for persistent/transient stores and exposes three targets: `"snapshot-origin"`, `"snapshot"`, and `"snapshot-merge"`.

## `sources/bpf-next/drivers/md/dm-stats.c`
- Purpose: per-region DM I/O statistics subsystem with optional precise timestamps and latency histograms, exposed via DM message commands.
- Important symbols: `struct dm_stat` describes one stats region set; `struct dm_stat_shared` holds in-flight counters and temporary aggregation buffers; `struct dm_stat_percpu` stores per-CPU counters/histograms. `shared_memory_amount` globally caps memory usage.
- Memory model: allocations use `dm_kvzalloc()`/`dm_kvfree()` with explicit shared-memory accounting to prevent user-triggered overconsumption. Cleanup may use `call_rcu`, `synchronize_rcu_expedited`, or `rcu_barrier` depending on vmalloc/RCU constraints.
- Data path integration: `dm_stats_account_io()` records start/end events, merge detection, jiffies or nanosecond durations, in-flight queue time, and histogram buckets. Fast path iterates active regions under RCU.
- Control plane: `dm_stats_message()` dispatches `@stats_create`, `@stats_delete`, `@stats_clear`, `@stats_list`, `@stats_print`, `@stats_print_clear`, and `@stats_set_aux`. `message_stats_create()` parses ranges, step sizes, optional `precise_timestamps` and `histogram:` features.
- Dependencies/integration: used by core/request paths through `dm_stats_account_io()` and `dm_stats_record_start()`. Requires suspend/resume callbacks during region creation to guarantee an exact starting point.
- Risks/study notes: arithmetic overflow checks are extensive and central to safety; 32-bit accounting requires IRQ disabling for correctness; histogram parsing and print paths are user-controlled, so bounds logic matters.

## `sources/bpf-next/drivers/md/dm-stats.h`
- Purpose: public internal interface for the DM statistics subsystem.
- Important symbols: `struct dm_stats` stores region list, mutex, per-CPU last-position cache, and `precise_timestamps` mode. `struct dm_stats_aux` carries per-I/O merge info and optional nanosecond start/duration.
- API surface: init/cleanup, message dispatcher, and hot-path accounting entry `dm_stats_account_io()`.
- Inline helpers: `dm_stats_used()` is a cheap list emptiness test; `dm_stats_record_start()` stamps `duration_ns` only when precise timing is enabled.
- Dependencies/integration: included by request-path code (`dm-rq.c`) and likely DM core for bio-based accounting.
- Study notes: header is intentionally small; most semantics live in `dm-stats.c`.

## `sources/bpf-next/drivers/md/dm-stripe.c`
- Purpose: striped DM target that maps logical sectors across multiple devices with fixed chunk size, plus limited error/event reporting and DAX support.
- Important symbols: `struct stripe_c` holds stripe count, stripe width, chunk size, per-stripe device/start offset array, and a work item for table events. `stripe_map_sector()` is the core logical-to-physical mapping routine.
- Constructor/config: `stripe_ctr()` validates `<stripes> <chunk_size> [<dev> <offset>]...`, requires target length divisibility by stripe count and chunk size, sets `ti->num_flush_bios`, discard/secure-erase/write-zeroes fanout counts, and `flush_bypasses_map = true`.
- Mapping behavior: normal bios map to one stripe; flushes use `dm_bio_get_target_bio_nr`; discard/secure erase/write zeroes use `stripe_map_range()` to carve per-stripe subranges. DAX helpers reuse mapping logic to redirect page offsets.
- Integration role: target `"striped"` advertises integrity/nowait/atomic-write/crypto pass-through features and emits INFO/TABLE/IMA status strings.
- Risks: arithmetic is branchy because both stripe count and chunk size may be non-powers-of-two; error eventing keys off device name string comparison in `stripe_end_io()` and only throttles by `DM_IO_ERROR_THRESHOLD`.
- Study notes: queue hints are meaningful here: `chunk_sectors`, `io_min`, `io_opt`, and discard limits are recomputed from chunk size and stripe count.

## `sources/bpf-next/drivers/md/dm-switch.c`
- Purpose: dynamic path-switching DM target for many fixed-size regions mapped to arbitrary backing devices, using a compact bit-packed region table.
- Important symbols: `struct switch_ctx` stores region geometry, bit widths, packed `region_table`, and `path_list`. `switch_region_table_read/write()` implement packed entry access. `switch_get_path_nr()` turns a sector offset into a region index and path choice.
- Constructor/config: `switch_ctr()` parses `<num_paths> <region_size> <num_optional_args> [paths...]`, currently requiring zero optional args, allocates a region table sized to `ti->len / region_size`, and initializes it in round-robin order.
- Runtime behavior: `switch_map()` remaps each bio to the selected path and offset. `switch_prepare_ioctl()` forwards ioctls only through the path for sector 0 and only if size matches exactly.
- Messaging: only `set_region_mappings` is supported. `process_set_region_mappings()` parses compact hex-based updates, including `Rcycle,num` repeat syntax, under a global `message_mutex`.
- Dependencies/integration: target `"switch"` advertises `DM_TARGET_NOWAIT`; uses vmalloc for large region tables and DM table helpers for path parsing and max I/O sizing.
- Risks/study notes: region table writes are not atomic across all architectures, and `switch_get_path_nr()` explicitly guards against torn reads by falling back to path 0. Message parser is performance-tuned but easy to misuse; bounds checks are critical.

## `sources/bpf-next/drivers/md/dm-sysfs.c`
- Purpose: sysfs bridge for mapped-device attributes under a `dm` kobject beneath the disk device.
- Important symbols: `struct dm_sysfs_attr` wraps generic `attribute` with DM-aware show/store callbacks. Static attributes are `name`, `uuid`, `suspended`, `use_blk_mq`, and `rq_based_seq_io_merge_deadline`.
- Behavior: generic `dm_attr_show()`/`dm_attr_store()` resolve `mapped_device` from `kobject`, invoke per-attribute handlers, and balance `dm_get`/`dm_put`.
- Integration role: `use_blk_mq` is compatibility-only and always reports `true`; `rq_based_seq_io_merge_deadline` is wired to deprecated handlers declared in `dm-rq.h`.
- Lifecycle: `dm_sysfs_init()` creates the kobject under `disk_to_dev(dm_disk(md))`; `dm_sysfs_exit()` drops it and waits for completion from the DM kobject release path.
- Risks/study notes: name/uuid helpers append `\n` via `strcat`, so they assume `dm_copy_name_and_uuid()` writes NUL-terminated strings into the provided buffer.

## `sources/bpf-next/drivers/md/dm-table.c`
- Purpose: DM table construction and validation core: target list management, device reference management, btree indexing, queue-limit calculation, mempool allocation, table typing, suspend/resume dispatch, and crypto-profile aggregation.
- Important symbols: `dm_table_create()`, `dm_table_add_target()`, `dm_table_complete()`, and `dm_table_destroy()` define the lifecycle. Indexing uses a cacheline-sized fixed fanout btree over `t->highs`. `dm_get_device()`/`dm_put_device()` manage per-table device references with mode upgrades.
- Table typing: `dm_table_determine_type()` classifies tables as bio-based, dax-bio-based, or request-based, enforcing constraints such as immutable singleton targets and request-stackable underlying queues for request-based mode.
- Resource setup: `dm_table_alloc_md_mempools()` chooses bioset layout differently for request-based vs bio-based tables, including `struct dm_rq_clone_bio_info` front padding or per-I/O front padding for `dm_target_io`/`dm_io`.
- Validation/integration: queue limits are stacked across targets and devices in `dm_calculate_queue_limits()` and finalized in `dm_table_set_restrictions()`, including discard/write-zeroes/secure-erase/flush/nowait/DAX/zoned/atomic-write/crypto capability propagation.
- Message parsing helpers: `dm_split_args()`, `dm_read_arg()`, `dm_read_arg_group()`, `dm_shift_arg()`, `dm_consume_args()` are shared infrastructure for target constructors and message parsers.
- Risks: this file encodes many global invariants. Misclassified table type, incorrect queue-limit stacking, or mismatched target/device capabilities can silently break higher layers. The crypto-profile path is especially subtle because new tables may not become more restrictive than the live queue.
- Study notes: this is the main integration point tying targets, queues, mempools, and `mapped_device` together; many target files depend on its helper contracts.

## `sources/bpf-next/drivers/md/dm-target.c`
- Purpose: target-type registry plus built-in `"error"` wildcard target implementation.
- Registry layer: `_targets` list protected by `_lock`; `dm_get_target_type()` optionally autoloads `dm-<name>` modules via `request_module()`, `dm_register_target()`/`dm_unregister_target()` manage global registration, and `dm_target_iterate()` exposes enumeration.
- Error target: `io_err_ctr()` optionally accepts a backing device and start sector solely to inherit limits and zoned reporting behavior; `io_err_map()` and `io_err_clone_and_map_rq()` always return `DM_MAPIO_KILL`.
- Important symbols: `struct io_err_c` holds optional backing device context; target methods include `iterate_devices`, `io_hints`, `direct_access`, and zoned `report_zones` when configured.
- Integration role: `"error"` is marked `DM_TARGET_WILDCARD | DM_TARGET_ZONED_HM | DM_TARGET_PASSES_INTEGRITY`, so table code may treat it specially when reasoning about wildcard tables or zoned capability.
- Risks/study notes: unregistering an unknown target is fatal (`BUG()`); the built-in target intentionally advertises discard support via `num_discard_bios = 1` with `discards_supported = true` so discards fail consistently rather than surfacing `-EOPNOTSUPP`.
