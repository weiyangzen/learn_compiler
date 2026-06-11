# Research: sources/bpf-next/block/blk-stat.c

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-stat.c`
- Purpose: per-queue request latency statistics collection and periodic callback dispatch.
- Important symbols/configuration: `blk_rq_stat_init()`, `blk_rq_stat_add()`, `blk_rq_stat_sum()`, `blk_stat_add()`, `blk_stat_alloc_callback()`, `blk_stat_add_callback()`, `blk_stat_remove_callback()`, `blk_stat_free_callback()`, `blk_stat_enable_accounting()`, `blk_stat_disable_accounting()`.
- Dependencies: uses per-CPU storage, RCU-protected callback lists, timers, queue stats state, and request timestamps populated by blk-mq.
- Integration role: blk-mq completion calls `blk_stat_add()` when `RQF_STATS` is set; consumers register bucketed callbacks that periodically aggregate CPU-local samples into shared stats.
- Risks: callback activation is timer-based and RCU-backed. The code assumes request timestamps are monotonic but guards against clock anomalies. Queue `QUEUE_FLAG_STATS` is shared between explicit callback use and generic accounting.
- Study notes: useful mental model: completion path appends raw latency into per-CPU buckets; timer callback drains and summarizes. The file does not define bucket policy, only plumbing.
