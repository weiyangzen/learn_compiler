# Research: sources/bpf-next/block/blk-stat.h

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-stat.h`
- Purpose: public/internal interface for block statistics callbacks and request latency buckets.
- Important symbols/configuration: `struct blk_stat_callback`, activation helpers `blk_stat_activate_nsecs()`, `blk_stat_activate_msecs()`, `blk_stat_deactivate()`, `blk_stat_is_active()`, plus allocation/add/remove/free APIs and `blk_rq_stat_*` helpers.
- Dependencies: request queues, timers, RCU, ktime/jiffies conversion.
- Integration role: defines the contract consumers implement: a `bucket_fn` classifies requests, a `timer_fn` consumes aggregated samples, and blk-mq drives data collection.
- Risks: lifecycle is strict: callbacks must be removed before free, and a callback instance is only meant for one queue. Activity status is inferred from timer state.
- Study notes: the comments are important here; they specify the intended execution model more clearly than the implementation file.
