# Research: sources/bpf-next/block/blk-mq.h

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-mq.h`
- Purpose: internal blk-mq declarations and fast-path inline helpers shared by block-mq implementation units.
- Important symbols/configuration: `struct blk_mq_ctxs`, `struct blk_mq_ctx`, `struct blk_mq_alloc_data`, constants like `BLK_MQ_NO_TAG`, `BLK_MQ_CPU_WORK_BATCH`, `BLK_MQ_INSERT_AT_HEAD`, mapping helpers `blk_mq_map_queue_type()`, `blk_mq_get_hctx_type()`, `blk_mq_map_queue()`, tag helpers, budget helpers, active-request accounting helpers, `hctx_may_queue()`, and `__blk_mq_run_dispatch_ops()`.
- Dependencies: depends on public `<linux/blk-mq.h>` types and local `blk-stat.h`; exposes interfaces consumed by `blk-mq.c`, PM, sysfs, and scheduler/QoS code.
- Integration role: defines the software-queue (`blk_mq_ctx`) side of CPU-to-hctx mapping and encapsulates policy in inlines, especially shared-tag accounting, poll capability, stopped-queue visibility, and driver-tag acquisition/release.
- Risks: many correctness rules are hidden in inlines, not call sites. `blk_mq_hctx_stopped()` and `__blk_mq_run_dispatch_ops()` embed memory-ordering and sleepability assumptions; misuse would be subtle. Shared-tag behavior differs based on both `BLK_MQ_F_TAG_QUEUE_SHARED` and `BLK_MQ_F_TAG_HCTX_SHARED`.
- Study notes: pair this header with `blk-mq.c`; many “simple” calls there actually inherit fairness, SRCU/RCU, or active-count semantics from these helpers.
