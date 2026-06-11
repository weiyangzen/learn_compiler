## `sources/bpf-next/block/blk-throttle.c`
- Implements the block-cgroup throttling policy for per-device BPS/IOPS limits. The core model is hierarchical: `throtl_grp` instances queue BIOs locally, then dispatch them upward through parent `throtl_service_queue`s until the top-level `throtl_data` issues them.
- Important machinery: `throtl_qnode` keeps local-vs-child traffic separated for round-robin fairness; `pending_tree` orders active groups by `disptime`; `pending_timer` and `dispatch_work` drive deferred dispatch; slice accounting lives in `slice_start/end`, `bytes_disp`, and `io_disp`.
- Configuration/integration: registers `blkcg_policy_throtl`; exposes legacy cgroup files like `throttle.read_bps_device` and unified `max`; bootstraps policy lazily via `blk_throtl_init()` from config writes; hot-path entry is `__blk_throtl_bio()`, teardown is `blk_throtl_exit()` / `blk_throtl_cancel_bios()`.
- Dependencies are tight with blkcg (`blkcg_activate_policy`, `blkg_*`, `blkg_rwstat_*`), queue locking (`q->queue_lock`), timer/workqueue infrastructure, and BIO flags such as `BIO_BPS_THROTTLED` and `BIO_TG_BPS_THROTTLED`.
- Main risks: subtle queue-lock/timer/workqueue ordering, carryover math across limit changes, jiffies-based rounding/overflow handling, and correctness of hierarchical propagation when groups are canceled or reconfigured mid-flight.
- Study notes: the most useful path to read is `__blk_throtl_bio()` -> `throtl_add_bio_tg()` -> timer-driven `throtl_pending_timer_fn()` -> `throtl_select_dispatch()` -> `tg_dispatch_one_bio()`. Also note the explicit split between BPS and IOPS queues.

## `sources/bpf-next/block/blk-throttle.h`
- Defines the internal data structures behind blk-throttle: `throtl_qnode`, `throtl_service_queue`, `throtl_grp`, and the `THROTL_TG_*` state flags.
- The header documents the fairness model well: BIOs are kept separated by source so a busy child group cannot monopolize a parent’s dispatch window.
- Key helpers are `pd_to_tg()`, `blkg_to_tg()`, `blk_throtl_activated()`, `blk_should_throtl()`, and the `blk_throtl_bio()` wrapper. `blk_should_throtl()` is also where stats are conditionally charged and where `has_rules_*` fast-paths bypass the subsystem.
- Compile-time integration is via `CONFIG_BLK_DEV_THROTTLING`: disabled builds get no-op stubs, so callers can invoke the API unconditionally.
- Risks/study points: `has_rules_bps/iops` are cached subtree summaries and must stay synchronized with config updates; the header also codifies the meaning of negative carryover in `bytes_disp/io_disp`, which is important for understanding live limit changes.

## `sources/bpf-next/block/blk-timeout.c`
- Provides generic block request timeout support plus optional failure-injection hooks under `CONFIG_FAIL_IO_TIMEOUT`.
- Core exported functions are `blk_abort_request()` for forcing immediate timeout handling, `blk_rq_timeout()` for capping far-future expiries, and `blk_add_timer()` for arming per-queue timeout timers from request deadlines.
- Failure-injection support includes `__blk_should_fake_timeout()`, boot param parsing (`fail_io_timeout=`), debugfs exposure, and per-partition sysfs helpers `part_timeout_show/store()` that toggle `QUEUE_FLAG_FAIL_IO`.
- Dependencies: queue timer state, `timeout_work`, fault-injection infrastructure, and `blk.h` constants like `BLK_MAX_TIMEOUT`.
- Risks/study notes: timeout scheduling is intentionally approximate (`blk_round_jiffies()`), and timer updates use tolerance to avoid constant churn; this file is infrastructure, not policy, so actual recovery behavior depends on queue timeout handlers elsewhere.

## `sources/bpf-next/block/blk-wbt.c`
- Implements writeback throttling (WBT) as an `rq_qos` module that dynamically limits buffered writes based on observed read latency.
- Central state is `struct rq_wb`: latency window (`win_nsec`, `cur_win_nsec`), enable mode (`WBT_STATE_*`), per-class wait queues, inflight accounting, and adaptive depth state in `rq_depth`.
- Control loop: `wbt_wait()` throttles incoming BIOs, `wbt_track()/wbt_issue()/wbt_done()` maintain state, and `wb_timer_fn()` periodically classifies latency as `LAT_OK`, `LAT_UNKNOWN(_WRITES)`, or `LAT_EXCEEDED` to call `scale_up()` / `scale_down()`.
- Integration points: attaches through `rq_qos_add()` in `wbt_init()`, uses blk-stat callbacks for latency samples, exposes tuning via `wbt_set_lat()`, and publishes debugfs stats under `CONFIG_BLK_DEBUG_FS`.
- Dependencies include `blk-stat`, `blk-rq-qos`, queue depth limits, `backing_dev_info`, and tracepoints in `trace/events/wbt.h`.
- Risks: heuristic behavior when read samples are sparse, negative `scale_step` behavior for write-only periods, and careful state transitions when enabling/disabling live on frozen/quiesced queues. Study `latency_exceeded()` and `get_limit()` first; they explain most runtime decisions.

## `sources/bpf-next/block/blk-wbt.h`
- Small public header for WBT control. It exposes `wbt_init_enable_default()`, `wbt_enable_default()`, `wbt_disable_default()`, `wbt_get_min_lat()`, `wbt_disabled()`, and `wbt_set_lat()`.
- Compile-time behavior is important: under `CONFIG_BLK_WBT=n`, nearly everything becomes an inline no-op, so callers do not need `#ifdef`s.
- Integration role is mainly queue lifecycle and sysfs/control-plane support rather than algorithm definition.
- Study note: this header tells you which WBT entry points are intended for use outside `blk-wbt.c`; all adaptive logic remains private.

## `sources/bpf-next/block/blk-zoned.c`
- Implements zoned block-device support across three areas: zone reporting/management ioctls, cached zone-condition/write-pointer tracking, and zone write plugging for serialized sequential writes and zone-append emulation.
- The core structure is `struct blk_zone_wplug`, a per-zone plug with refcounting, BIO queue, work item, cached condition, and write-pointer offset. It is stored in a hashed per-disk table and serviced either by per-plug work or a per-disk worker thread.
- Important exported paths: `blkdev_report_zones()`, `blkdev_report_zones_cached()`, `blkdev_get_zone_info()`, `blkdev_zone_mgmt()`, `blk_revalidate_disk_zones()`, `blk_zone_issue_zeroout()`, and submission/completion helpers like `blk_zone_plug_bio()` and `blk_zone_write_plug_bio_endio()`.
- Dependencies are broad: `blk-mq`, request/BIO submission paths, queue limit fields (`chunk_sectors`, open/active zone limits), RCU, mempools, kthreads, tracepoints, and zoned-device driver callbacks (`report_zones`, `submit_bio`).
- Main risks are concurrency and state drift: refcount + RCU lifetime, lock ordering around plug mutation, stale write-pointer recovery via `BLK_ZONE_WPLUG_NEED_WP_UPDATE`, and explicit abort behavior when mixing native zone append with regular writes.
- Study notes: start with `blk_zone_plug_bio()` for the submission path, then `blk_zone_write_plug_finish_request()` / `blk_zone_write_plug_bio_endio()` for release of plugs, and finally `blk_revalidate_disk_zones()` for how the cache is initially built and refreshed.

## `sources/bpf-next/block/blk.h`
- Internal block-layer umbrella header. It defines core helpers, prototypes, and config-dependent inline glue used across the other files in this subset.
- Relevant symbols here include queue entry helpers (`blk_try_enter_queue()`, `bio_queue_enter()`), timeout hooks (`blk_rq_timeout()`, `blk_add_timer()`), merge/split helpers (`bio_attempt_back_merge()`, `__bio_split_to_limits()`), queue freeze/debugfs helpers, request refcount helpers, and the zoned wrappers under `CONFIG_BLK_DEV_ZONED`.
- Integration role is central: `blk-throttle.c`, `blk-zoned.c`, `blk-timeout.c`, `bsg-lib.c`, `disk-events.c`, and `elevator.c` all consume APIs declared here.
- Risks/study notes: many semantics are hidden in inline helpers and compile-time stubs; for this subset, `blk_wait_io()`, `blk_zone_bio_endio()`, `blk_zone_finish_request()`, and `blk_time_get_ns()` are especially important because they bridge subsystem-specific behavior into common submission/completion flow.

## `sources/bpf-next/block/bsg-lib.c`
- Helper library for building BSG-backed blk-mq queues. It converts generic block requests into `bsg_job` objects, handles user-buffer mapping, and delegates actual transport execution to driver-supplied callbacks.
- Main symbols: `struct bsg_set`, `bsg_transport_sg_io_fn()` for SG v4 passthrough, `bsg_job_get()/bsg_job_put()/bsg_job_done()`, `bsg_queue_rq()`, `bsg_setup_queue()`, and `bsg_remove_queue()`.
- Dependencies include blk-mq request allocation/completion, SG/SCSI UAPI, scatterlist mapping, and timeout support via `blk_should_fake_timeout()` and the queue timeout op.
- Integration role: low-level drivers call `bsg_setup_queue()` with `job_fn` and optional `timeout_fn`; this file wires that into a request queue plus the `bsg` character-device frontend from `bsg.c`.
- Risks: cleanup paths are intricate, especially for bidirectional requests (`bidi_rq`), user mappings, and request lifetime via `kref`; `bsg_prepare_job()` also depends on `nr_phys_segments` being valid when mapping payload SGs.
- Study note: follow the request lifecycle `bsg_queue_rq()` -> driver `job_fn` -> `bsg_job_done()` -> `bsg_complete()` -> `bsg_teardown_job()`.

## `sources/bpf-next/block/bsg.c`
- Implements the `/dev/bsg/*` frontend and SG v4 / io_uring passthrough ABI for BSG devices.
- `struct bsg_device` binds a request queue to a char device, with knobs for queue depth, timeout, reserved buffer size, ioctl passthrough function, and optional io_uring command handler.
- Core operations: `bsg_ioctl()` handles SG/legacy SCSI commands plus BSG-specific queue controls; `bsg_uring_cmd()` validates required io_uring feature bits and delegates to the device-specific handler; `bsg_register_queue()` / `bsg_unregister_queue()` manage device creation and the optional sysfs `bsg` link from the disk queue.
- Dependencies: cdev/class infrastructure, block queue reference pinning (`blk_get_queue()` / `blk_put_queue()`), SG/SCSI UAPI structs, and optionally `bsg-lib.c` which supplies a generic `sg_io_fn`.
- Risks/study notes: the ABI is intentionally compatibility-heavy; `SG_IO` behavior is delegated, not implemented here. `bsg_check_uring_features()` is a notable policy gate because it hard-requires big SQE/CQE support.

## `sources/bpf-next/block/disk-events.c`
- Provides generic disk-event polling, pending-event tracking, uevent emission, and sysfs control for devices that implement `check_events`.
- Core state lives in `struct disk_events`: block depth, pending/clearing bitmasks, per-disk polling interval, and delayed work. The work function calls back into `disk->fops->check_events()`.
- Main API: `disk_block_events()`, `disk_unblock_events()`, `disk_flush_events()`, `disk_check_media_change()`, `disk_force_media_change()`, and lifecycle helpers `disk_alloc_events()`, `disk_add_events()`, `disk_del_events()`, `disk_release_events()`.
- User-visible integration: sysfs attributes `events`, `events_async`, and `events_poll_msecs`, plus module parameter `block.events_dfl_poll_msecs`.
- Risks: blocking and clearing intentionally interact in nontrivial ways; `disk_clear_events()` ignores the normal block count and manually merges `mask` with `ev->clearing` to avoid races with `disk_flush_events()`.
- Study note: `disk_check_events()` is the center of the subsystem; it performs driver polling, updates `pending`, rearms work, bumps disk sequence numbers, and emits uevents.

## `sources/bpf-next/block/early-lookup.c`
- Implements early-boot block-device lookup before the root filesystem is mounted.
- Supports multiple syntaxes in `early_lookup_bdev()`: `PARTUUID=`, `PARTLABEL=`, `/dev/<name>`, `<major>:<minor>`, and raw encoded device numbers. `devt_from_partuuid()` also supports `/PARTNROFF=%d`.
- Dependencies: `block_class` iteration, `partition_meta_info` (`uuid`, `volname`), and helper functions like `part_devt()` and `new_decode_dev()`.
- Integration role is boot-time root-device resolution and diagnostics; `printk_all_partitions()` prints currently known block devices when root lookup fails.
- Risks/study notes: this only matches partition-table metadata, not filesystem UUIDs; parsing is deliberately strict for `PARTUUID`; device names with slashes are normalized to `!` to match internal naming.

## `sources/bpf-next/block/elevator.c`
- Core I/O scheduler framework for blk-mq queues: registration, lookup, request-merge helpers, request hash/RB-tree support, sysfs switching, and queue attach/detach.
- Important symbols: `elv_merge()`, `elv_attempt_insert_merge()`, `elv_rqhash_*()`, `elv_rb_*()`, `elv_register()/elv_unregister()`, `elevator_set_default()/elevator_set_none()`, and sysfs handlers `elv_iosched_show()/store()`.
- Scheduler switching is mediated by `struct elv_change_ctx` and `elevator_change()` / `elevator_switch()`, which freeze and quiesce queues, allocate scheduler resources, detach the old scheduler, and attach/register the new one.
- Dependencies include `elevator.h`, blk-mq scheduler resource allocation, kobject/sysfs, module refcounting, request merging helpers from `blk.h`, and queue freeze/update locks.
- Risks: the switch path is lock-heavy and failure-sensitive; fallback behavior intentionally prefers leaving the queue on `"none"` rather than attempting complex rollback. The merge hash also lazily scrubs non-mergeable requests when encountered.
- Study notes: the hot data-path pieces are `elv_merge()` and the request hash helpers; the control-plane path is `elv_iosched_store()` -> `elevator_change()`.

## `sources/bpf-next/block/elevator.h`
- Defines the internal scheduler contract shared by the elevator core and scheduler implementations.
- Key types: `enum elv_merge`, `struct elevator_tags`, `struct elevator_resources`, `struct elv_change_ctx`, `struct elevator_mq_ops`, `struct elevator_type`, and `struct elevator_queue`.
- Important configuration points are the function-pointer table in `elevator_mq_ops` and the scheduler identity/debug/sysfs metadata in `elevator_type`.
- Integration role: `elevator.c` consumes these definitions, while concrete schedulers must implement the mandatory ops checked at registration time (`finish_request`, `insert_requests`, `dispatch_request`).
- Risks/study notes: lifetime is split across module refs, kobject refs, and scheduler-private resources; the header is the best map for what a scheduler may hook into, but registration-time validation in `elv_register()` is what enforces minimum completeness.
