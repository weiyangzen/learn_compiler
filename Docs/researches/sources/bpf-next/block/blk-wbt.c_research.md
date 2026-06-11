# Research: sources/bpf-next/block/blk-wbt.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/blk-wbt.c`
- Implements writeback throttling (WBT) as an `rq_qos` module that dynamically limits buffered writes based on observed read latency.
- Central state is `struct rq_wb`: latency window (`win_nsec`, `cur_win_nsec`), enable mode (`WBT_STATE_*`), per-class wait queues, inflight accounting, and adaptive depth state in `rq_depth`.
- Control loop: `wbt_wait()` throttles incoming BIOs, `wbt_track()/wbt_issue()/wbt_done()` maintain state, and `wb_timer_fn()` periodically classifies latency as `LAT_OK`, `LAT_UNKNOWN(_WRITES)`, or `LAT_EXCEEDED` to call `scale_up()` / `scale_down()`.
- Integration points: attaches through `rq_qos_add()` in `wbt_init()`, uses blk-stat callbacks for latency samples, exposes tuning via `wbt_set_lat()`, and publishes debugfs stats under `CONFIG_BLK_DEBUG_FS`.
- Dependencies include `blk-stat`, `blk-rq-qos`, queue depth limits, `backing_dev_info`, and tracepoints in `trace/events/wbt.h`.
- Risks: heuristic behavior when read samples are sparse, negative `scale_step` behavior for write-only periods, and careful state transitions when enabling/disabling live on frozen/quiesced queues. Study `latency_exceeded()` and `get_limit()` first; they explain most runtime decisions.
