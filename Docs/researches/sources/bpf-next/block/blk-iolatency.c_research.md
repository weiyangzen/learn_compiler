# Research: sources/bpf-next/block/blk-iolatency.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-iolatency.c`
- Purpose: rq-qos + blkcg latency controller that throttles lower-priority cgroups when configured peers exceed latency targets. It accounts at bio scope, so latency spans the full block layer rather than device service time only.
- Important symbols: `struct blk_iolatency` is the per-disk controller; `struct iolatency_grp` is per-blkg state; `child_latency_info` carries parent-side scaling state; `blkcg_iolatency_ops` wires `.throttle`, `.done_bio`, `.exit`; `iolatency_files[]` exposes the cgroup `latency` file.
- Core behavior: throttling is hierarchical and peer-oriented. `check_scale_change()` applies parent scaling cookies to children; `scale_cookie_change()` / `scale_change()` adjust queue depth and eventually switch to induced delay via `blkcg_use_delay()` when depth bottoms out at 1.
- Stats/config: rotational devices use `blk_rq_stat.mean`; non-rotational devices use a miss-rate heuristic (`missed < max(total/10,1)`). Window size is derived from `min_lat_nsec` and clamped to `100ms..1s`; HDDs also maintain a long-term moving average via `calc_load()`.
- Enable path: accounting is globally gated by `enable_cnt` and `enabled`. `blkiolatency_enable_work_fn()` freezes the queue before toggling `QUEUE_FLAG_BIO_ISSUE_TIME`, preventing inflight-accounting imbalance during enable/disable transitions.
- Integration role: plugs into rq-qos (`rq_qos_add()`), blkcg policy registration, queue timer recovery, and blkcg delay helpers. `iolatency_set_limit()` lazily initializes rq-qos/policy on first config write and parses `target=<usec>|max`.
- Risks: heavy concurrency and state sharing across per-cpu stats, timer, workqueue, and completion path; correctness depends on queue freeze during enable flips and careful atomic/cookie updates. SSD behavior is not percentile math in a general sense; it is specifically a 10% miss threshold against `min_lat_nsec`.
- Study notes: follow the lifecycle `iolatency_set_limit()` -> `iolatency_set_min_lat_nsec()` -> submit path `blkcg_iolatency_throttle()` -> completion path `blkcg_iolatency_done_bio()` -> periodic recovery in `blkiolatency_timer_fn()`.
