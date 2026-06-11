# Research: sources/bpf-next/block/blk-throttle.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/blk-throttle.c`
- Implements the block-cgroup throttling policy for per-device BPS/IOPS limits. The core model is hierarchical: `throtl_grp` instances queue BIOs locally, then dispatch them upward through parent `throtl_service_queue`s until the top-level `throtl_data` issues them.
- Important machinery: `throtl_qnode` keeps local-vs-child traffic separated for round-robin fairness; `pending_tree` orders active groups by `disptime`; `pending_timer` and `dispatch_work` drive deferred dispatch; slice accounting lives in `slice_start/end`, `bytes_disp`, and `io_disp`.
- Configuration/integration: registers `blkcg_policy_throtl`; exposes legacy cgroup files like `throttle.read_bps_device` and unified `max`; bootstraps policy lazily via `blk_throtl_init()` from config writes; hot-path entry is `__blk_throtl_bio()`, teardown is `blk_throtl_exit()` / `blk_throtl_cancel_bios()`.
- Dependencies are tight with blkcg (`blkcg_activate_policy`, `blkg_*`, `blkg_rwstat_*`), queue locking (`q->queue_lock`), timer/workqueue infrastructure, and BIO flags such as `BIO_BPS_THROTTLED` and `BIO_TG_BPS_THROTTLED`.
- Main risks: subtle queue-lock/timer/workqueue ordering, carryover math across limit changes, jiffies-based rounding/overflow handling, and correctness of hierarchical propagation when groups are canceled or reconfigured mid-flight.
- Study notes: the most useful path to read is `__blk_throtl_bio()` -> `throtl_add_bio_tg()` -> timer-driven `throtl_pending_timer_fn()` -> `throtl_select_dispatch()` -> `tg_dispatch_one_bio()`. Also note the explicit split between BPS and IOPS queues.
