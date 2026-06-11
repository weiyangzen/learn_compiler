## `sources/bpf-next/drivers/md/bcache/btree.c`
Purpose: core bcache btree implementation covering node read/write I/O, in-memory node cache, allocation/reuse, insertion/splitting, full and initial GC, root walking helpers, and keybuf scans.
Important symbols/configuration: `btree_io_wq`; `struct btree` dirty/write/journal-flush flags; `mca_*` cache management; `bch_btree_node_get()`, `bch_btree_insert()`, `btree_split()`, `bch_btree_gc()`, `bch_btree_check()`; GC pacing via `MAX_GC_TIMES_SHIFT`, `GC_SLEEP_MS*`, `GC_NODES_MIN`.
Dependencies/integration: uses `bch_btree_*` keyset helpers, extent/btree key ops from `extents.c`, `bch_submit_bbio()` from `io.c`, journaling refs/flush coordination from `journal.c`, and cache/bucket metadata from `bcache.h`.
Risks: concurrency is delicate around `lock`, `write_lock`, `io_mutex`, RCU hash lookup, and journal-flush races; several retry loops spin with `udelay(1)`; insertion/GC correctness depends on reserve guarantees and exact journal pin handoff; many TODOs indicate known fragility around errors, writeback ordering, and GC.
Study notes: follow the lifecycle `node_get -> read_done -> map/insert -> leaf dirty or node write -> journal pin release`; the memory cache (“mca”) is a reserve-backed eviction system, not just an LRU; GC both marks bucket reachability and may rewrite/coalesce nodes.

## `sources/bpf-next/drivers/md/bcache/btree.h`
Purpose: public btree contract, core data structures, locking/walk macros, and small inline helpers used across bcache.
Important symbols/configuration: `struct btree_write`, `struct btree`, `enum btree_flags`, `struct btree_op`, `struct btree_check_state`; traversal macros `bcache_btree()` and `bcache_btree_root()` encode lock level policy and retry-on-`-EINTR`.
Dependencies/integration: includes `bset.h` and `debug.h`; exported APIs are consumed by request, journal, GC, moving GC, and debug code.
Risks: heavy macro control flow hides lock/unlock and wait cleanup; `rw_lock()/rw_unlock()` increment `seq` on write lock transitions, so cache-miss placeholder logic depends on callers preserving that protocol.
Study notes: the file-level comments are the best map of intended invariants: log-structured nodes on disk, reserve-backed node allocation, journal pinning of dirty leaves, and lock escalation through `op->lock`.

## `sources/bpf-next/drivers/md/bcache/debug.c`
Purpose: optional debug verification and debugfs dumping for bcache metadata.
Important symbols/configuration: under `CONFIG_BCACHE_DEBUG`, `bch_btree_verify()` rereads a node from disk and compares sorted in-memory vs on-disk contents; `bch_data_verify()` rereads data I/O and byte-compares buffers. Under `CONFIG_DEBUG_FS`, `bch_dump_*` exposes a key scan file per cache set.
Dependencies/integration: uses `verify_data`/`verify_ondisk` scratch buffers from btree cache setup, keybuf scan helpers from `btree.c`, and extent text formatting from `extents.c`.
Risks: debug verify can `panic()` on mismatch; readback verification serializes on `verify_lock` and waits on I/O, so it is intentionally intrusive.
Study notes: the debugfs dump path is a thin wrapper around `bch_keybuf_next_rescan()`, which makes it useful for understanding how keybuf iteration is intended to work.

## `sources/bpf-next/drivers/md/bcache/debug.h`
Purpose: compile-time debug feature interface.
Important symbols/configuration: real declarations for `bch_btree_verify()` and `bch_data_verify()` under `CONFIG_BCACHE_DEBUG`, otherwise no-op inlines; convenience macros expose debug toggles such as `expensive_debug_checks(c)`.
Dependencies/integration: included widely so callers can invoke debug hooks unconditionally.
Risks: behavior changes substantially by config; some validation paths in `extents.c` only run when these macros enable expensive checks.
Study notes: this header is mostly a feature gate and documents which debug knobs are expected on `cache_set`/`cached_dev`.

## `sources/bpf-next/drivers/md/bcache/extents.c`
Purpose: key semantics layer for both interior btree pointers and leaf data extents: validation, pretty-printing, sort/merge rules, and insert fixups for overlapping extents.
Important symbols/configuration: `bch_btree_keys_ops` and `bch_extent_keys_ops`; `__bch_btree_ptr_invalid()`, `__bch_extent_invalid()`, `bch_extent_insert_fixup()`, `bch_extent_merge()`, `bch_extent_sort_fixup()`.
Dependencies/integration: plugged into `bch_btree_keys_init()` from `btree.c`; relies on bucket/gen/GC state from `cache_set`; dirty-sector accounting calls `bcache_dev_sectors_dirty_add()`.
Risks: correctness depends on precise overlap surgery during insert and sort fixup; replace operations validate that found extents still match the original replacement key; “expensive” pointer checks opportunistically lock `bucket_lock`, so invariant checking is partial.
Study notes: btree pointer ops and extent ops share the same generic bset engine but enforce different invariants; for leaves, the hardest logic is overlap splitting/trimming plus dirty accounting updates.

## `sources/bpf-next/drivers/md/bcache/extents.h`
Purpose: small interface for extent/pointer validation and text formatting, plus exported key-ops tables.
Important symbols/configuration: `bch_btree_keys_ops`, `bch_extent_keys_ops`, `bch_extent_to_text()`, `__bch_btree_ptr_invalid()`, `__bch_extent_invalid()`.
Dependencies/integration: consumed by btree, debug, and any code that needs human-readable keys or external validation.
Risks: minimal; it exposes low-level validation helpers that assume callers already have meaningful `cache_set`/`bkey` state.
Study notes: use this header as the handoff point between generic bset code and bcache-specific key semantics.

## `sources/bpf-next/drivers/md/bcache/features.c`
Purpose: converts on-disk feature bitmaps into printable strings for sysfs/user reporting.
Important symbols/configuration: `struct feature`, `feature_list[]`, and `compose_feature_string(type)` macro; currently only `BCH_FEATURE_INCOMPAT_LOG_LARGE_BUCKET_SIZE` is named as `"large_bucket"`.
Dependencies/integration: reads feature flags from `c->cache->sb`; paired with definitions in `features.h`.
Risks: output coverage depends entirely on `feature_list[]`; unsupported or unnamed bits will not be described here even if detected elsewhere.
Study notes: the bracket formatting marks enabled features inline; compat, ro-compat, and incompat all share the same formatter pattern.

## `sources/bpf-next/drivers/md/bcache/features.h`
Purpose: defines bcache feature-bit ABI for superblock compatibility handling.
Important symbols/configuration: feature class constants, incompat bits `OBSO_LARGE_BUCKET` and `LOG_LARGE_BUCKET_SIZE`, supported masks, `BCH_HAS_*_FEATURE` macros, generated accessors via `BCH_FEATURE_*_FUNCS`, and unknown-feature checks.
Dependencies/integration: tied to `struct cache_sb` version gating via `BCACHE_SB_VERSION_CDEV_WITH_FEATURES`; used by feature printing and likely mount/open validation elsewhere.
Risks: these values are on-disk compatibility ABI; changing masks or support sets changes how old/new kernels interpret metadata.
Study notes: only incompat features are defined here; compat and ro-compat support masks are currently zero.

## `sources/bpf-next/drivers/md/bcache/io.c`
Purpose: low-level bio helpers for metadata I/O plus cache/backing-device I/O error accounting and congestion tracking.
Important symbols/configuration: `bch_bbio_alloc()/free()`, `bch_submit_bbio()`, `bch_bbio_endio()`, `bch_count_backing_io_errors()`, `bch_bbio_count_io_errors()`.
Dependencies/integration: metadata paths in btree/journal/request use `bbio`; error counters feed cache-set disable/error handling and congestion heuristics used by request bypass decisions.
Risks: congestion score is updated from elapsed microseconds in endio paths; incorrect thresholds or counter drift would affect bypass behavior globally.
Study notes: `struct bbio` carries both the key and submit timestamp, making it the metadata I/O transport object across the subsystem.

## `sources/bpf-next/drivers/md/bcache/journal.c`
Purpose: journal replay, marking, reclaim, flushing, and write staging for leaf-key updates and metadata root state.
Important symbols/configuration: replay helpers `journal_read_bucket()`, `bch_journal_read()`, `bch_journal_mark()`, `bch_journal_replay()`; live write path `bch_journal()`, `journal_wait_for_write()`, `journal_try_write()`, `journal_reclaim()`, `btree_flush_write()`.
Dependencies/integration: journal entries are `jset`s containing keys plus root/uuid/prio metadata; btree leaves keep journal pin refs, and reclaim may trigger targeted dirty-node flushes through `__bch_btree_node_write()`.
Risks: open-entry FIFO accounting is central and subtle; reclaim correctness depends on matching journal pin refs in dirty btree nodes; comments explicitly note that replace operations are not journaled and require compensating flush behavior.
Study notes: the main control loop is “append keys to current jset, hold FIFO ref, write journal entry, later flush btree nodes so refs drop and old journal buckets can be reclaimed.”

## `sources/bpf-next/drivers/md/bcache/journal.h`
Purpose: journal design notes, on-heap/on-stack journal data structures, and external journal API.
Important symbols/configuration: `struct journal_replay`, `struct journal_write`, `struct journal`, `struct journal_device`; constants `JSET_BITS`, `BTREE_FLUSH_NR`, `JOURNAL_PIN`, and `journal_full()`.
Dependencies/integration: embedded `struct journal` lives in `cache_set`; `journal_device` lives in `cache`; APIs are used by request paths, btree writes, and cache-set startup/recovery.
Risks: the documented design explicitly relies on journal entries never spanning buckets and on FIFO refcounts being safely decrementable without resizing.
Study notes: this header’s comments explain why oldest-open-journal tracking exists and why btree dirty-node flushing is the backpressure mechanism when the journal fills.

## `sources/bpf-next/drivers/md/bcache/movinggc.c`
Purpose: moving/copying garbage collector that relocates live extents out of sparsely used buckets selected after mark GC.
Important symbols/configuration: `moving_pred()` filters keys whose buckets have `GC_MOVE`; `struct moving_io` chains read-then-reinsert replace I/O; `bch_moving_gc()` builds a heap of candidate buckets based on `GC_SECTORS_USED`.
Dependencies/integration: uses `keybuf` scanning from btree code, `bch_data_insert()` from request path for reinsertion, and bucket GC marks from the main GC pass.
Risks: relocation is asynchronous and bounded by `moving_in_flight`; stale-pointer detection after read can fail a move; correctness relies on replace inserts rather than ordinary journaled writes.
Study notes: this is not the mark/sweep GC itself; it is a compaction pass run after `bch_btree_gc_finish()` to free fragmented buckets opportunistically.

## `sources/bpf-next/drivers/md/bcache/request.c`
Purpose: main I/O front end for cached and flash-only devices, covering bypass decisions, cache lookup, cache-miss fill, write caching/writeback, and detached-device fallback.
Important symbols/configuration: `struct search` orchestrates a request; `struct data_insert_op` drives cache insertion; key entry points are `cached_dev_submit_bio()` and `flash_dev_submit_bio()`. Bypass policy uses `check_should_bypass()`, congestion via `bch_get_congested()`, and sequential-I/O tracking.
Dependencies/integration: reads search the btree via `bch_btree_map_keys()`; cache fills and writes go through `bch_data_insert()` and journaling; moving GC/writeback overlap is screened through `keybuf` helpers.
Risks: many asynchronous branches share `s->iop.status` and recovery flags; cache-miss placeholder insertion depends on sequence-checked write-lock upgrade; dirty-cache read failures are intentionally not recovered from backing storage because returned data might be stale.
Study notes: follow requests as closure pipelines rather than simple function calls; the same insertion machinery is reused for normal writes, cache-miss fills, writeback, and moving GC.

## `sources/bpf-next/drivers/md/bcache/request.h`
Purpose: request-path public types and entry points.
Important symbols/configuration: `struct data_insert_op` packs closure state, target bio/cache set, write mode flags, generated keylist, and optional `replace_key`; exported APIs cover cached-device and flash-device submission plus `bch_data_insert()`.
Dependencies/integration: included by request consumers and moving GC; flags map directly onto behavior in `request.c` and journaling/btree insertion.
Risks: the packed bitfield/union state is mutated across async callbacks, so readers need to treat it as a state machine, not a passive parameter block.
Study notes: this header is the minimal view of how data insertion is abstracted for multiple callers.

## `sources/bpf-next/drivers/md/bcache/stats.c`
Purpose: cache hit/miss/bypass accounting and sysfs exposure with rolling averages.
Important symbols/configuration: kobject-backed `cache_stats`; periodic EWMA rescaling via `scale_accounting()`; exported helpers `bch_mark_cache_accounting()`, `bch_mark_cache_miss_collision()`, `bch_mark_sectors_bypassed()`.
Dependencies/integration: request path updates collectors; sysfs wiring depends on macros from `sysfs.h`; timer/closure lifetime ties stats teardown to cache-set shutdown.
Risks: counters are stored left-shifted by 16 and periodically rescaled, so consumers must read through the provided sysfs formatting rather than assuming raw units.
Study notes: totals and rolling windows are updated by draining atomics into four snapshots on each timer tick, not on every I/O completion.

## `sources/bpf-next/drivers/md/bcache/stats.h`
Purpose: declarations for accounting collectors, exported stat snapshots, and management APIs.
Important symbols/configuration: `struct cache_stat_collector`, `struct cache_stats`, `struct cache_accounting`; init/add-kobj/clear/destroy and mark helper prototypes.
Dependencies/integration: used by cache-set and cached-device initialization plus request-path accounting updates.
Risks: lifetime management matters because `cache_accounting` owns both a timer and kobjects.
Study notes: the split between atomic collector fields and exported `cache_stats` mirrors the batching/rescaling design implemented in `stats.c`.
