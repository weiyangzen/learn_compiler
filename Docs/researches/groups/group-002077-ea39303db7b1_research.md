## `sources/bpf-next/drivers/md/dm-cache-target.c`
Purpose: device-mapper `cache` target implementation. It maps I/O between `origin_dev` and `cache_dev`, tracks dirty/discard state, coordinates promotions/demotions/writeback, persists metadata through `dm-cache-metadata`, and exposes constructor/status/message hooks via `cache_target`.

Important symbols/configuration:
- `struct cache` is the runtime state: devices, geometry (`sectors_per_block`, `origin_blocks`, `cache_size`), metadata handle `cmd`, policy, dirty/discard/invalid bitsets, migration counters, workqueue items, `dm_bio_prison_v2`, `dm_io_tracker`, and `batcher committer`.
- Modes split into metadata mode (`CM_WRITE`, `CM_READ_ONLY`, `CM_FAIL`) and I/O mode (`CM_IO_WRITEBACK`, `CM_IO_WRITETHROUGH`, `CM_IO_PASSTHROUGH`), configured by parsed feature args like `writeback`, `writethrough`, `passthrough`, `metadata2`, `no_discard_passdown`.
- `struct batcher` batches commit-dependent continuations and bios; `commit_op()` wraps `dm_cache_commit()`.
- Migration flow centers on `struct dm_cache_migration` and staged workers `mg_lock_writes() -> mg_copy()/overwrite() -> mg_upgrade_lock() -> mg_update_metadata() -> mg_complete()`.
- Core tunable: `migration_threshold` with default `2048`; periodic commit via `COMMIT_PERIOD`.

Dependencies:
- DM internals: `dm.h`, `dm_bio_prison_v2`, `dm-cache-metadata`, `dm-io-tracker`, `dm-cache-background-tracker`.
- Copy engine: `dm_kcopyd`.
- Policy API: `policy_lookup*`, `policy_get_background_work`, `policy_*dirty`, `policy_emit_config_values`, etc.
- Kernel workqueues, bitsets, bioset, mempool, rwsems, atomic counters.

Integration role:
- Constructor path `cache_ctr() -> parse_cache_args() -> cache_create()` wires metadata/cache/origin devices, opens metadata, creates policy/workqueue/prison/copy client, and installs DM target methods.
- Fast path `cache_map()` handles remap/deferral for normal I/O, discard, and flush; `cache_end_io()` releases prison locks and I/O accounting.
- Resume/suspend path persists dirty/discard/hints (`sync_metadata()`), reloads mappings/discards (`cache_preresume()`), and drives periodic worker activity (`do_waker`, `check_migrations`).
- Message/status interfaces support runtime config and passthrough invalidation (`invalidate_cblocks`).

Risks:
- Concurrency is dense: prison locks, `background_work_lock`, batcher state, and bitset updates are spread across request and worker context; regressions here are likely subtle.
- `continue_after_commit()` / `issue_after_commit()` appear to queue work when `commit_scheduled` is already true, which is counterintuitive and worth checking against expected batcher semantics.
- Metadata failures degrade mode and abort transactions; many callers continue in reduced mode, so error-path testing matters.
- Dirty/discard state is mirrored across in-memory bitsets, policy state, and on-disk metadata; sync bugs can corrupt cache semantics after crash/reload.

Study notes:
- Read this with the lifecycle split in mind: constructor/resume, bio mapping, migration/invalidation workers, metadata sync, teardown.
- The key correctness boundary is “data move completed and quiesced” before metadata update/commit.
- `passthrough` mode is not just a routing switch; writes invalidate cached mappings.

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

## `sources/bpf-next/drivers/md/dm-clone-metadata.h`
Purpose: public metadata API for `dm-clone-target.c`. It documents the lifecycle, commit model, read-only transitions, hydration queries, and metadata sizing constants.

Important symbols/configuration:
- Constants: `DM_CLONE_METADATA_BLOCK_SIZE`, `DM_CLONE_METADATA_MAX_SECTORS`, warning threshold `DM_CLONE_METADATA_MAX_SECTORS_WARNING`, `SPACE_MAP_ROOT_SIZE`.
- Opaque handle: `struct dm_clone_metadata`.
- Mutators: `dm_clone_set_region_hydrated()`, `dm_clone_cond_set_range()`.
- Transactional APIs: `dm_clone_metadata_pre_commit()`, `dm_clone_metadata_commit()`, `dm_clone_metadata_abort()`.
- Mode controls: `dm_clone_metadata_set_read_only()`, `dm_clone_metadata_set_read_write()`.
- Query helpers: hydration completion/range/next-unhydrated/metadata space usage.

Dependencies:
- Depends on persistent-data headers for block-size and metadata sizing constants.

Integration role:
- Serves as the narrow contract between clone target logic and metadata persistence.
- The comments encode concurrency rules that the target must honor, especially around interrupt safety and read-only transitions.

Risks:
- The API has mixed context guarantees: `dm_clone_set_region_hydrated()` is interrupt-safe, `dm_clone_cond_set_range()` is explicitly not safe with interrupts disabled.
- The header documents ordering assumptions around read-only mode and reload; misuse in callers can desynchronize `region_map`.

Study notes:
- The two-phase commit description here is the best high-level summary for the metadata design.
- Pay attention to which functions may block versus which only take spinlocks.

## `sources/bpf-next/drivers/md/dm-clone-target.c`
Purpose: device-mapper `clone` target. It presents a destination device that gradually hydrates from a read-only source device, routing reads/writes based on per-region hydration state and persisting progress through `dm-clone-metadata`.

Important symbols/configuration:
- `struct clone` stores metadata/source/dest devices, region geometry (`region_size`, `region_shift`, `nr_regions`), deferred bio lists, hydration thresholds/batch size, workqueue state, kcopyd client, and mode/flags.
- Feature flags: `DM_CLONE_DISCARD_PASSDOWN`, `DM_CLONE_HYDRATION_ENABLED`, `DM_CLONE_HYDRATION_SUSPENDED`.
- Metadata modes mirror cache target patterns: `CM_WRITE`, `CM_READ_ONLY`, `CM_FAIL`.
- Hydration tracking uses `struct dm_clone_region_hydration` plus a hash table (`HASH_TABLE_BITS = 15`) to serialize work per region and attach deferred bios.
- Runtime tunables: `hydration_threshold`, `hydration_batch_size`, plus messages `enable_hydration` / `disable_hydration`.

Dependencies:
- DM core/target APIs, `dm-clone-metadata`, `dm_kcopyd`, workqueues, mempool, bio utilities, block queue limits.
- Uses destination flushes (`blkdev_issue_flush`) to make metadata commits crash-safe.

Integration role:
- Constructor `clone_ctr()` parses devices/region/features/core args, opens metadata, allocates hydration structures, and registers flush/discard support.
- Fast path `clone_map()` routes:
  - hydrated regions -> destination,
  - unhydrated reads -> source,
  - unhydrated writes -> remap to destination and trigger hydration.
- Hydration completion updates metadata, wakes deferred bios, and may defer REQ_FUA completion until commit.
- Worker path batches normal deferred bios, deferred discards, deferred flush/FUA completion, metadata commits, and background hydration.

Risks:
- Hydration and I/O share state through per-bucket locks, target-wide bio lists, and atomic counters; suspension ordering relies on memory barriers (`smp_mb__after_atomic()`).
- `clone_endio()` only decrements `ios_in_flight`; worker wakeups after I/O quiescence depend on hydration callback and periodic waker, so starvation behavior is worth inspecting.
- Commit failure path forces read-only/fail mode and reloads the in-core bitset; writes arriving during or after degradation will change behavior sharply.
- Background batching logic (`__batch_hydration`, `hydration_copy`) assumes adjacent-region grouping and careful `hydrations_in_flight` accounting.

Study notes:
- The target’s correctness hinges on one invariant: a region is marked hydrated only after its destination contents are durable.
- Distinguish foreground hydration (write-triggered, possibly overwrite shortcut) from background hydration (copy idle regions in batches).
- Discard is treated as “fast hydration” by marking regions hydrated without copying.

## `sources/bpf-next/drivers/md/dm-core.h`
Purpose: internal device-mapper core header shared by `dm.c`, `dm-rq.c`, and `dm-table.c`. It defines core runtime structures and flags that targets should not directly dereference, but target code in this subset depends on the surrounding contracts.

Important symbols/configuration:
- `struct mapped_device`: suspend/table/type locks, live table pointer, queue/disk objects, deferred bio queues, event machinery, stats, mempools, and various feature flags.
- `struct dm_table`: target array/indexing, queue mode, device list, event callback, mempools, integrity/flush capability flags.
- `struct dm_io` and `struct dm_target_io`: per-original-bio and per-clone-bio tracking used by DM core for splitting/cloning/accounting/requeue.
- Limits/constants: `DM_RESERVED_MAX_IOS`, `DM_MAX_TARGETS`, `DM_MAX_TARGET_PARAMS`, `DM_TABLE_MAX_DEPTH`.
- Flag enums include mapped-device state bits (`DMF_*`) and I/O flags (`DM_IO_*`, `DM_TIO_*`).

Dependencies:
- Block layer internals (`blk-mq`, crypto profile, tracepoints), DM public headers, IMA hooks.

Integration role:
- Explains why targets can rely on services like per-I/O private data, remapped-I/O accounting, deferred bios during suspend, and status/event propagation.
- Inline helpers like `dm_message_test_buffer_overflow()` and `dm_table_get_target()` support core-side orchestration around targets.

Risks:
- This header is explicitly internal; target code must treat `mapped_device`/`dm_table` as opaque outside sanctioned helpers.
- The abundance of state flags and queue modes means behavior often depends on core-side suspend/requeue context not visible in target files.

Study notes:
- For this subset, the useful takeaway is structural context: DM core owns cloning/splitting/accounting, while targets plug into `ctr/map/end_io/status/message`.
- `ti->accounts_remapped_io`, `ti->per_io_data_size`, flush/discard counters in target code map onto the core machinery declared here.
