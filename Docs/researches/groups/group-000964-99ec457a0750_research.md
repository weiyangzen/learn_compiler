## `sources/bpf-next/block/blk-mq.c`
- Purpose: core implementation of Linux block multiqueue request handling. It owns request allocation, software/hardware queue mapping, dispatch, completion, timeout handling, queue freeze/quiesce, hotplug reactions, plug flushing, tag-set / hctx lifecycle, and queue creation/destruction.
- Important symbols/configuration: `blk_mq_submit_bio()`, `blk_mq_alloc_request*()`, `blk_mq_insert_request()`, `blk_mq_dispatch_rq_list()`, `blk_mq_start_request()`, `blk_mq_complete_request()`, `blk_mq_end_request*()`, `blk_mq_requeue_request()`, `blk_mq_timeout_work()`, `blk_mq_run_hw_queue*()`, `blk_mq_alloc_tag_set()`, `blk_mq_init_allocated_queue()`, `blk_mq_update_nr_hw_queues()`. Compile-time branches materially change behavior for `CONFIG_LOCKDEP`, `CONFIG_BLK_MQ_STACKING`, `CONFIG_BLK_CGROUP`, `CONFIG_BLK_RQ_ALLOC_TIME`, `CONFIG_SMP`.
- Dependencies: tightly coupled to `blk-mq.h`, scheduler hooks (`blk-mq-sched.h`), QoS hooks (`blk-rq-qos.h`), stats (`blk-stat.h`), runtime PM (`blk-pm.h`), crypto, integrity, zone/flush handling, SRCU/RCU, CPU hotplug, softirq, and tag allocator helpers declared elsewhere.
- Integration role: this is the central execution path between `bio` submission and low-level driver `mq_ops` (`queue_rq`, `queue_rqs`, `complete`, `timeout`, `poll`). It also mediates optional elevator, rq_qos, PM, stats, flush, polling, and shared-tag fairness.
- Risks: extremely concurrency-sensitive. Correctness depends on queue freeze depth, `q_usage_counter` lifetime, request refcounts, shared-tag active request accounting, explicit memory barriers around STOPPED/restart and waitqueue registration, and special handling for passthrough, flush, polled, zoned, cloned, and scheduler-tagged requests. Reconfiguration (`nr_hw_queues`, CPU hotplug) has fallback paths that must preserve mappings and avoid UAF.
- Study notes: read in layers: `bio -> rq allocation`, `rq insert/plug`, `dispatch/tag/budget`, `start/completion`, then lifecycle (`tag_set`, `hctx`, `ctx`, CPU hotplug). The `__blk_mq_run_dispatch_ops()` wrapper in the header is key for understanding RCU/SRCU execution context.

## `sources/bpf-next/block/blk-mq.h`
- Purpose: internal blk-mq declarations and fast-path inline helpers shared by block-mq implementation units.
- Important symbols/configuration: `struct blk_mq_ctxs`, `struct blk_mq_ctx`, `struct blk_mq_alloc_data`, constants like `BLK_MQ_NO_TAG`, `BLK_MQ_CPU_WORK_BATCH`, `BLK_MQ_INSERT_AT_HEAD`, mapping helpers `blk_mq_map_queue_type()`, `blk_mq_get_hctx_type()`, `blk_mq_map_queue()`, tag helpers, budget helpers, active-request accounting helpers, `hctx_may_queue()`, and `__blk_mq_run_dispatch_ops()`.
- Dependencies: depends on public `<linux/blk-mq.h>` types and local `blk-stat.h`; exposes interfaces consumed by `blk-mq.c`, PM, sysfs, and scheduler/QoS code.
- Integration role: defines the software-queue (`blk_mq_ctx`) side of CPU-to-hctx mapping and encapsulates policy in inlines, especially shared-tag accounting, poll capability, stopped-queue visibility, and driver-tag acquisition/release.
- Risks: many correctness rules are hidden in inlines, not call sites. `blk_mq_hctx_stopped()` and `__blk_mq_run_dispatch_ops()` embed memory-ordering and sleepability assumptions; misuse would be subtle. Shared-tag behavior differs based on both `BLK_MQ_F_TAG_QUEUE_SHARED` and `BLK_MQ_F_TAG_HCTX_SHARED`.
- Study notes: pair this header with `blk-mq.c`; many “simple” calls there actually inherit fairness, SRCU/RCU, or active-count semantics from these helpers.

## `sources/bpf-next/block/blk-pm.c`
- Purpose: request-queue runtime power-management coordination for block devices using request-based I/O.
- Important symbols/configuration: `blk_pm_runtime_init()`, `blk_pre_runtime_suspend()`, `blk_post_runtime_suspend()`, `blk_pre_runtime_resume()`, `blk_post_runtime_resume()`.
- Dependencies: uses queue freeze/unfreeze from blk-mq, PM-only queue gating, `percpu_ref` mode switching, and Linux runtime PM APIs (`pm_runtime_*`, `pm_request_autosuspend()`).
- Integration role: bridges runtime PM state transitions with queue admission control so suspend only happens when no non-PM requests are active, and resume re-enables request flow.
- Risks: suspend path relies on precise sequencing: set `pm_only`, freeze queue, switch `q_usage_counter` to atomic, then test zero. Breaking the ordering would allow races with `blk_queue_enter()` or suspend with in-flight I/O.
- Study notes: this file is small but important for how PM interacts with blk-mq freezing. The comments explain why `percpu_ref_tryget`/atomic switching is used instead of normal queue entry.

## `sources/bpf-next/block/blk-pm.h`
- Purpose: lightweight PM helpers used on fast paths, with `CONFIG_PM` gating.
- Important symbols/configuration: `blk_pm_resume_queue()`, `blk_pm_mark_last_busy()`.
- Dependencies: depends on queue `dev`, `rpm_status`, `blk_queue_pm_only()`, `RQF_PM`, and runtime PM core.
- Integration role: lets I/O paths cheaply decide whether a queue must be resumed before use, and ensures non-PM requests refresh runtime-PM last-busy timestamps.
- Risks: semantics differ sharply under `CONFIG_PM=n`, where helpers become no-ops / always-allow; callers must tolerate both. `blk_pm_mark_last_busy()` intentionally excludes PM-tagged requests.
- Study notes: this header explains why request flags matter for PM accounting and why PM wakeups are coupled to queue state, not individual bios.

## `sources/bpf-next/block/blk-rq-qos.c`
- Purpose: generic infrastructure for block request QoS modules: throttling, tracking, merge notifications, completion notifications, and adaptive queue-depth helpers.
- Important symbols/configuration: `rq_wait_inc_below()`, `rq_qos_wait()`, `rq_depth_calc_max_depth()`, `rq_depth_scale_up()`, `rq_depth_scale_down()`, `rq_qos_add()`, `rq_qos_del()`, `rq_qos_exit()`, plus the `__rq_qos_*` chain walkers.
- Dependencies: driven by `struct rq_qos` / `rq_qos_ops` from the header, queue freezing via blk-mq, waitqueues, atomics, and queue flags.
- Integration role: supplies a composable linked-list of QoS policies attached to a queue; blk-mq submission/issue/requeue/completion sites call into this chain.
- Risks: `rq_qos_wait()` is race-heavy; it relies on wake function token acquisition, explicit waitqueue removal ordering, and cleanup callbacks to avoid leaked inflight tokens or stuck waiters. QoS add/del freeze the queue to guarantee no in-flight I/O while mutating the chain.
- Study notes: separate the file into two concerns: callback fan-out (`__rq_qos_*`) and waiting/depth control (`rq_wait`, `rq_depth`). The latter is policy-neutral infrastructure reused by concrete QoS implementations.

## `sources/bpf-next/block/blk-rq-qos.h`
- Purpose: types and inline wrappers for rq_qos registration and invocation.
- Important symbols/configuration: `enum rq_qos_id`, `struct rq_wait`, `struct rq_qos`, `struct rq_qos_ops`, `struct rq_depth`, and inline wrappers like `rq_qos_throttle()`, `rq_qos_track()`, `rq_qos_done()`, `rq_qos_merge()`, `rq_qos_done_bio()`.
- Dependencies: public block types, blk-mq, wait/atomic APIs, and debugfs attrs.
- Integration role: gives queues a linked-list extension point for QoS modules, while keeping fast-path call sites cheap via flag checks and inlines.
- Risks: wrappers intentionally gate some hooks differently; e.g. `rq_qos_done()` skips passthrough requests, while `rq_qos_done_bio()` must handle stacked-device cases where `BIO_QOS_*` flags survive on a queue without local QoS. Missing these distinctions can cause bad accounting or NULL dereferences.
- Study notes: read together with call sites in `blk-mq.c` and depth updates in `blk-settings.c` (`blk_set_queue_depth()`).

## `sources/bpf-next/block/blk-settings.c`
- Purpose: validation, normalization, stacking, and update logic for `queue_limits` and queue-level device properties.
- Important symbols/configuration: `blk_validate_limits()`, `blk_set_default_limits()`, `queue_limits_commit_update*()`, `blk_stack_limits()`, `queue_limits_stack_bdev()`, `queue_limits_stack_integrity()`, `blk_set_queue_depth()`, `blk_queue_rq_timeout()`. Specialized validators cover zoned devices, integrity metadata, discard/write-zeroes, and atomic writes.
- Dependencies: interacts with blk-mq freeze/unfreeze, rq_qos depth-change notifications, BDI tuning, integrity types (`t10_pi_tuple`, `crc64_pi_tuple`), and queue feature/flag bits.
- Integration role: this file is the policy gate for driver-provided and stacked-device limits before they become visible to I/O path logic or sysfs.
- Risks: many fields are interdependent, and invalid combinations are downgraded or rejected. Atomic writes and integrity handling are especially constraint-heavy. Stacking logic can silently mark a top device misaligned and zero/trim unsupported capabilities.
- Study notes: `blk_validate_limits()` is the main normalization pass; `blk_stack_limits()` is the main composition pass. Most sysfs limit writes in `blk-sysfs.c` eventually flow through these validators.

## `sources/bpf-next/block/blk-stat.c`
- Purpose: per-queue request latency statistics collection and periodic callback dispatch.
- Important symbols/configuration: `blk_rq_stat_init()`, `blk_rq_stat_add()`, `blk_rq_stat_sum()`, `blk_stat_add()`, `blk_stat_alloc_callback()`, `blk_stat_add_callback()`, `blk_stat_remove_callback()`, `blk_stat_free_callback()`, `blk_stat_enable_accounting()`, `blk_stat_disable_accounting()`.
- Dependencies: uses per-CPU storage, RCU-protected callback lists, timers, queue stats state, and request timestamps populated by blk-mq.
- Integration role: blk-mq completion calls `blk_stat_add()` when `RQF_STATS` is set; consumers register bucketed callbacks that periodically aggregate CPU-local samples into shared stats.
- Risks: callback activation is timer-based and RCU-backed. The code assumes request timestamps are monotonic but guards against clock anomalies. Queue `QUEUE_FLAG_STATS` is shared between explicit callback use and generic accounting.
- Study notes: useful mental model: completion path appends raw latency into per-CPU buckets; timer callback drains and summarizes. The file does not define bucket policy, only plumbing.

## `sources/bpf-next/block/blk-stat.h`
- Purpose: public/internal interface for block statistics callbacks and request latency buckets.
- Important symbols/configuration: `struct blk_stat_callback`, activation helpers `blk_stat_activate_nsecs()`, `blk_stat_activate_msecs()`, `blk_stat_deactivate()`, `blk_stat_is_active()`, plus allocation/add/remove/free APIs and `blk_rq_stat_*` helpers.
- Dependencies: request queues, timers, RCU, ktime/jiffies conversion.
- Integration role: defines the contract consumers implement: a `bucket_fn` classifies requests, a `timer_fn` consumes aggregated samples, and blk-mq drives data collection.
- Risks: lifecycle is strict: callbacks must be removed before free, and a callback instance is only meant for one queue. Activity status is inferred from timer state.
- Study notes: the comments are important here; they specify the intended execution model more clearly than the implementation file.

## `sources/bpf-next/block/blk-sysfs.c`
- Purpose: sysfs/debugfs registration and queue attribute implementation for block queues, including blk-mq-specific attributes.
- Important symbols/configuration: attribute handlers for `nr_requests`, `async_depth`, `read_ahead_kb`, queue limits, rotational/iostats/write-cache flags, zoned settings, `rq_affinity`, polling, `io_timeout`, and optional WBT latency. Registration paths: `blk_register_queue()`, `blk_unregister_queue()`, `blk_queue_ktype`.
- Dependencies: queue limit update APIs from `blk-settings.c`, blk-mq freeze/quiesce/update APIs, elevator locking/switching, rq_qos/WBT helpers, debugfs, crypto sysfs, independent access ranges, and queue registration flags.
- Integration role: this is the user/kernel configuration surface for queue behavior. Writes often freeze or quiesce the queue, validate new limits, and then re-enable I/O. Registration also brings up blk-mq sysfs/debugfs and default scheduler state.
- Risks: locking is nontrivial. Different attributes use `limits_lock`, `elevator_lock`, `sysfs_lock`, `update_nr_hwq_lock`, or freeze/quiesce sequences. `queue_requests_store()` is especially delicate because it interacts with scheduler tag growth and elevator switching. Visibility callbacks hide unsupported zoned / timeout features dynamically.
- Study notes: map each writable attribute to its underlying state transition. Most limit writes use `queue_limits_start_update()` + `queue_limits_commit_update_frozen()`, while non-limit behavior toggles often manipulate queue flags directly.
