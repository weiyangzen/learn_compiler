## `sources/bpf-next/block/blk-iolatency.c`
- Purpose: rq-qos + blkcg latency controller that throttles lower-priority cgroups when configured peers exceed latency targets. It accounts at bio scope, so latency spans the full block layer rather than device service time only.
- Important symbols: `struct blk_iolatency` is the per-disk controller; `struct iolatency_grp` is per-blkg state; `child_latency_info` carries parent-side scaling state; `blkcg_iolatency_ops` wires `.throttle`, `.done_bio`, `.exit`; `iolatency_files[]` exposes the cgroup `latency` file.
- Core behavior: throttling is hierarchical and peer-oriented. `check_scale_change()` applies parent scaling cookies to children; `scale_cookie_change()` / `scale_change()` adjust queue depth and eventually switch to induced delay via `blkcg_use_delay()` when depth bottoms out at 1.
- Stats/config: rotational devices use `blk_rq_stat.mean`; non-rotational devices use a miss-rate heuristic (`missed < max(total/10,1)`). Window size is derived from `min_lat_nsec` and clamped to `100ms..1s`; HDDs also maintain a long-term moving average via `calc_load()`.
- Enable path: accounting is globally gated by `enable_cnt` and `enabled`. `blkiolatency_enable_work_fn()` freezes the queue before toggling `QUEUE_FLAG_BIO_ISSUE_TIME`, preventing inflight-accounting imbalance during enable/disable transitions.
- Integration role: plugs into rq-qos (`rq_qos_add()`), blkcg policy registration, queue timer recovery, and blkcg delay helpers. `iolatency_set_limit()` lazily initializes rq-qos/policy on first config write and parses `target=<usec>|max`.
- Risks: heavy concurrency and state sharing across per-cpu stats, timer, workqueue, and completion path; correctness depends on queue freeze during enable flips and careful atomic/cookie updates. SSD behavior is not percentile math in a general sense; it is specifically a 10% miss threshold against `min_lat_nsec`.
- Study notes: follow the lifecycle `iolatency_set_limit()` -> `iolatency_set_min_lat_nsec()` -> submit path `blkcg_iolatency_throttle()` -> completion path `blkcg_iolatency_done_bio()` -> periodic recovery in `blkiolatency_timer_fn()`.

## `sources/bpf-next/block/blk-ioprio.c`
- Purpose: blkcg policy that rewrites `bio->bi_ioprio` by cgroup policy, including writeback I/O that `ioprio_set()` does not cover.
- Important symbols: `enum prio_policy`, `policy_name[]`, `struct ioprio_blkcg`, `blkcg_set_ioprio()`, and `ioprio_files[]` exposing `prio.class`.
- Config surface: `prio.class` accepts `no-change`, `promote-to-rt`, `restrict-to-be`, `idle`, `none-to-rt`. `ioprio_set_prio_policy()` uses `sysfs_match_string()` and stores the enum directly.
- Enforcement: `blkcg_set_ioprio()` is a leaf helper called on bios. RT promotion sets RT class level 4 for non-RT requests; the BE/IDLE path uses `max_t()` over encoded priorities so the cgroup policy can only reduce priority or fill in `IOPRIO_CLASS_NONE`.
- Integration role: pure blkcg policy registration with per-cgroup `cpd` allocation/free; no rq-qos and no queue-specific state.
- Risks: enum values intentionally overlap with I/O priority class values in the BE/IDLE path, so future enum changes would be easy to break. `POLICY_NONE_TO_RT` is only an alias in logic, not in stored value.
- Study notes: read this together with `blk-ioprio.h`; the runtime hook is just one function, so most of the file is policy plumbing.

## `sources/bpf-next/block/blk-ioprio.h`
- Purpose: small feature gate for the cgroup I/O-priority hook.
- Important symbols: `blkcg_set_ioprio(struct bio *bio)` declaration, compiled only with `CONFIG_BLK_CGROUP_IOPRIO`.
- Integration role: lets generic block code call `blkcg_set_ioprio()` unconditionally while compiling to a no-op when the config is off.
- Risks: behavior disappears entirely behind config; callers must not rely on side effects beyond priority rewrite.
- Study notes: this header is ABI-relevant only as a compile-time contract, not a policy definition.

## `sources/bpf-next/block/blk-lib.c`
- Purpose: exported generic block helpers for discard, zeroout, and secure erase bio generation/submission.
- Important symbols: `blk_alloc_discard_bio()`, `__blkdev_issue_discard()`, `blkdev_issue_discard()`, `__blkdev_issue_zeroout()`, `blkdev_issue_zeroout()`, `blkdev_issue_secure_erase()`.
- Discard path: `bio_discard_limit()` aligns work to discard granularity and partition offset, then helpers split large ranges into chained discard bios and submit under a plug.
- Zeroing path: prefers `REQ_OP_WRITE_ZEROES` via `bio_write_zeroes_limit()` / `__blkdev_issue_write_zeroes()`, with page-backed fallback via `largest_zero_folio()` unless `BLKDEV_ZERO_NOFALLBACK` is set.
- Validation: zeroout and secure erase enforce logical-block alignment and reject read-only devices. WRITE ZEROES support is treated as runtime-variable; I/O failure may downgrade support and convert errors to `-EOPNOTSUPP`.
- Integration role: low-level utility layer used by higher block/filesystem code; most user-visible entry points are exported symbols.
- Risks: subtle runtime capability changes for WRITE ZEROES, alignment requirements, and large loops relying on `cond_resched()` for latency. `__blkdev_issue_zeroout()` returns success after building bios; completion errors surface later through submit/wait wrappers.
- Study notes: compare paired internal/public APIs: `__blkdev_issue_*` build/chain bios, public `blkdev_issue_*` variants own plugging and synchronous submission.

## `sources/bpf-next/block/blk-map.c`
- Purpose: maps user, kernel, or bvec-backed buffers into passthrough requests, choosing zero-copy when possible and bounce/copy paths when necessary.
- Important symbols: `struct bio_map_data`, `bio_copy_user_iov()`, `bio_map_user_iov()`, `blk_rq_map_user_iov()`, `blk_rq_unmap_user()`, `blk_rq_map_kern()`, `blk_rq_append_bio()`.
- User mapping: `blk_rq_map_user_iov()` decides between direct mapping and copying based on alignment, iterator type, DMA boundary constraints, and optional `rq_map_data`. Copy paths keep deep-copied iterator metadata in `bio->bi_private` for completion/unmap.
- Kernel mapping: `blk_rq_map_kern()` maps directly unless the buffer is misaligned or on the stack, in which case `bio_copy_kern()` allocates zeroed pages and copies data in/out on completion.
- Merge/append: `blk_rq_append_bio()` validates the bio against queue limits through `bio_split_io_at()` and then updates request segment accounting, tail linkage, and gap state.
- Integration role: central plumbing for SG_IO / passthrough style requests and block drivers expecting a filled request bio chain.
- Risks: unmap correctness depends on process context for readback (`current->mm`); direct-mapped pages must be released differently from copied pages; `-EREMOTEIO` from limit mismatch is translated to fallback or `-EINVAL` depending on call path.
- Study notes: the key mental split is “map” versus “copy”, with `bio->bi_private` indicating the copy/unmap bookkeeping path.

## `sources/bpf-next/block/blk-merge.c`
- Purpose: block-layer bio splitting and request/bio merge logic, enforcing queue limits, segment rules, cgroup/integrity/crypto compatibility, and scheduler interactions.
- Important symbols: `bio_split_io_at()`, `bio_submit_split_bioset()`, `bio_split_rw()`, `bio_split_write_zeroes()`, `ll_back_merge_fn()`, `blk_attempt_bio_merge()`, `blk_mq_sched_try_merge()`.
- Splitting: computes legal split points from queue limits such as max sectors, segment count, virtual boundary gaps, logical/physical block alignment, discard granularity, zone append rules, and atomic write constraints. `REQ_NOWAIT` bios fail with `-EAGAIN` instead of being split.
- Merging: back/front/discard merges require operation, cgroup, integrity, crypto, write-hint/stream, ioprio, and atomic-write compatibility. Mixed failfast attributes are normalized via `blk_rq_set_mixed_merge()`.
- Accounting/integration: updates segment counts, request length, stats, tracepoints, rq-qos merge hooks, scheduler merge callbacks, and zone-write-plugging behavior.
- Risks: very subtle invariants around virtual gaps, bvec splitting, zone append non-splittability, and polled I/O (`bio_clear_polled()` when splitting). A bad limit combination can make a bio unsplittable and fail with `-EINVAL`.
- Study notes: separate the file into two concerns: “how a bio is cut to fit hardware” and “when existing requests/bios can be coalesced without violating semantics”.

## `sources/bpf-next/block/blk-mq-cpumap.c`
- Purpose: helpers for sizing and building CPU-to-hardware-queue maps for blk-mq.
- Important symbols: `blk_mq_num_possible_queues()`, `blk_mq_num_online_queues()`, `blk_mq_map_queues()`, `blk_mq_hw_queue_to_node()`, `blk_mq_map_hw_queues()`.
- Mapping behavior: default mapping uses `group_cpus_evenly()` and falls back to queue 0-offset assignment for all possible CPUs if grouping fails. Device-aware mapping consults `dev->bus->irq_get_affinity`.
- Integration role: used during queue-map setup and NUMA placement of hctx resources.
- Risks: fallback mapping can discard IRQ/topology locality. Reverse lookup in `blk_mq_hw_queue_to_node()` is linear and meant only for init time.
- Study notes: this file is policy-lite; the interesting decision point is whether the bus supplies IRQ affinity or the block layer has to synthesize a mapping.

## `sources/bpf-next/block/blk-mq-debugfs.c`
- Purpose: debugfs surface for request queues, hardware contexts, software contexts, tags, schedulers, and rq-qos instances.
- Important symbols: `blk_mq_debugfs_attr`, `blk_mq_debugfs_queue_attrs[]`, `blk_mq_debugfs_hctx_attrs[]`, `blk_mq_debugfs_ctx_attrs[]`, `__blk_mq_debugfs_rq_show()`, `blk_mq_debugfs_register*()`.
- Exposed state: queue flags/state, `pm_only`, requeue list, zone write plugs, hctx state/flags/type/tags/dispatch/busy lists, ctx request lists, and per-request formatted dumps including op, flags, tags, and state.
- Write support: queue `state` accepts `run`, `start`, or `kick`, and refuses writes on dying queues to avoid use-after-free.
- Locking/integration: seq iterators take queue or hctx spinlocks as needed; some views take `elevator_lock`; debugfs registration asserts lock ordering against `debugfs_mutex`, `elevator_lock`, and `rq_qos_mutex`.
- Risks: diagnostic output races with live request transitions; `hctx_busy_show()` explicitly documents request state may change while iterating. Debugfs registration is conditional on parent directories already existing.
- Study notes: this file is best read as a catalog of observability hooks rather than core I/O logic.

## `sources/bpf-next/block/blk-mq-debugfs.h`
- Purpose: debugfs interface declarations and config-gated stubs for blk-mq.
- Important symbols: `struct blk_mq_debugfs_attr`, request-show helpers, registration/unregistration APIs, and `queue_zone_wplugs_show()`.
- Integration role: provides the shared attr contract used by core queue, scheduler, and rq-qos debugfs registration code.
- Config behavior: under `CONFIG_BLK_DEBUG_FS` real functions exist; otherwise everything compiles to inline no-ops. Zoned write-plug display is further gated by `CONFIG_BLK_DEV_ZONED`.
- Risks: callers must tolerate feature disappearance at compile time; attr users must follow the “either `.show` or `.seq_ops`” convention.
- Study notes: this header is mostly about keeping debugfs support optional without scattering `#ifdef`s through callers.

## `sources/bpf-next/block/blk-mq-dma.c`
- Purpose: blk-mq DMA/scatterlist mapping iterators for request payload and integrity payload, including P2PDMA and IOVA-based mapping.
- Important symbols: `struct blk_map_iter`, `struct blk_dma_iter`, `blk_rq_dma_map_iter_start()`, `blk_rq_dma_map_iter_next()`, `__blk_rq_map_sg()`, and integrity counterparts.
- Iteration model: `blk_map_iter_next()` walks bvecs across chained bios, coalescing physically mergeable adjacent segments up to `get_max_segment_size()`. `blk_rq_map_iter_init()` also handles `RQF_SPECIAL_PAYLOAD`.
- DMA mapping: first segment decides P2P mode via `pci_p2pdma_state()`. If allowed and gap/alignment permit, the code tries IOVA allocation + `dma_iova_link()/sync()`, otherwise it falls back to per-segment `dma_map_phys()`.
- Scatterlist export: `__blk_rq_map_sg()` and `blk_rq_map_integrity_sg()` convert the iterator stream into SG entries, reusing `blk_next_sg()` to avoid premature termination bits.
- Integration role: this is the bridge between request bio layout and driver-facing DMA/SG submission.
- Risks: partial IOVA-link failures must unwind through `dma_iova_destroy()`. Mapping mode depends on physical-gap constraints and P2P state; a request can start in P2P bus-address mode and bypass normal DMA unmap expectations.
- Study notes: the file’s core abstraction is “iterate physical vectors once, then choose DMA or SG materialization on top”.

## `sources/bpf-next/block/blk-mq-sched.c`
- Purpose: blk-mq scheduling framework for dispatch, merge interaction, scheduler resource allocation, and scheduler debugfs wiring.
- Important symbols: `blk_mq_sched_mark_restart_hctx()`, `blk_mq_sched_dispatch_requests()`, `blk_mq_sched_bio_merge()`, `blk_mq_alloc_sched_tags()`, `blk_mq_init_sched()`, `blk_mq_exit_sched()`.
- Dispatch paths: if an elevator exists, requests come from `dispatch_request()` with budget handling and optional multi-hctx sorting; otherwise dispatch falls back to software ctx queues. `-EAGAIN` is used specifically to rerun when `hctx->dispatch` stayed non-empty and flushes might starve.
- Restart/fairness: `BLK_MQ_S_SCHED_RESTART` is synchronized with a barrier before rerunning hardware queues. `blk_mq_next_ctx()` and ctx-based dispatch round-robin across software queues.
- Scheduler resources: alloc/free helpers manage scheduler tags and scheduler-private data, including batch allocation across all queues in a shared tag set via `xarray` of `elv_change_ctx`.
- Integration role: central glue between core blk-mq dispatch, elevator ops, scheduler-owned tags, and debugfs registration.
- Risks: subtle lifetime and locking rules around `q->elevator`, shared tags, and batch scheduler switching. Dispatch loops deliberately stop on budget or driver-tag failure to avoid misleading scheduler heuristics.
- Study notes: split the file mentally into runtime dispatch/merge behavior and administrative scheduler resource management.

## `sources/bpf-next/block/blk-mq-sched.h`
- Purpose: public internal header for blk-mq scheduler operations and inline scheduler hooks.
- Important symbols: merge/dispatch declarations, `MAX_SCHED_RQ`, `blk_mq_alloc_sched_data()`, `blk_mq_sched_allow_merge()`, `blk_mq_sched_completed_request()`, `blk_mq_set_min_shallow_depth()`, `blk_mq_is_sync_read()`.
- Integration role: wraps optional elevator ops behind small inlines so core request paths can call scheduler features cheaply and conditionally.
- Semantics: `bio_mergeable()` is defined here as lack of `REQ_NOMERGE_FLAGS`; scheduler callbacks only fire when `RQF_USE_SCHED` is set.
- Risks: some helpers assume scheduler tags/elevator are present when higher-level flags say so; misuse of `RQF_USE_SCHED` would violate that contract.
- Study notes: this file is the compact map of “what the rest of block core expects from a scheduler”.

## `sources/bpf-next/block/blk-mq-sysfs.c`
- Purpose: sysfs object model for blk-mq queues, hardware contexts, and CPU contexts.
- Important symbols: kobject release hooks, `blk_mq_hw_ctx_sysfs_entry`, `default_hw_ctx_attrs` (`nr_tags`, `nr_reserved_tags`, `cpu_list`), `blk_mq_sysfs_init()/deinit()`, `blk_mq_sysfs_register()/unregister()`.
- Object hierarchy: queue owns `mq_kobj`; each hctx gets a numbered directory under `mq`; each mapped software context becomes `cpuN` under its hctx. Release hooks free per-cpu ctx storage, hctx cpumask/context arrays, and `ctx_map`.
- Access control: hctx attribute reads take `q->elevator_lock`. Registration/unregistration of hctxs is serialized under `tag_list_lock`.
- Integration role: user-visible sysfs exposure of blk-mq topology and tag counts, tied to disk registration state.
- Risks: registration failure must unwind partially-added kobjects correctly; `blk_mq_sysfs_unregister_hctxs()` is conditional on queue registration state, so callers must respect lifecycle ordering.
- Study notes: this file is mostly kobject plumbing; the only surfaced data here is queue topology/capacity, not live I/O state.

## `sources/bpf-next/block/blk-mq-tag.c`
- Purpose: scalable bitmap-based driver-tag allocator with support for reserved tags, shared-tag fairness, busy iteration, and teardown under SRCU.
- Important symbols: `__blk_mq_tag_busy()`, `__blk_mq_tag_idle()`, `blk_mq_get_tag()`, `blk_mq_put_tag()`, `blk_mq_tagset_busy_iter()`, `blk_mq_init_tags()`, `blk_mq_free_tags()`, `blk_mq_unique_tag()`.
- Allocation behavior: normal vs reserved tags use different `sbitmap_queue`s. Blocking allocation loops run the hardware queue, prepare to wait, sleep, then remap `ctx/hctx/tags` because CPU-to-hctx mapping may have changed while sleeping.
- Fairness/shared tags: active queue count is tracked in `tags->active_queues`; wake batch is recalculated when a queue becomes busy/idle. Shared-tag activity uses `QUEUE_FLAG_HCTX_ACTIVE` on the request queue rather than hctx-local state.
- Iteration APIs: several bitmap walkers expose “all requests”, “started busy requests in a tag set”, or “requests on a queue/hctx”, with reference taking and SRCU protection where needed.
- Lifetime: `blk_mq_free_tags()` frees bitmap state immediately but defers freeing request pages via `call_srcu()` if static request pages were allocated.
- Risks: tag allocation can succeed and still be thrown away if the destination hctx is marked inactive; callers must handle `BLK_MQ_NO_TAG` retries. Busy iterators rely on `tags->rqs[]` having been published after bit setting, so they explicitly tolerate `NULL`.
- Study notes: the main themes are fairness under shared tags, sleep/retry correctness when mappings change, and safe request iteration while completions race.
