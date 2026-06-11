# Research: sources/bpf-next/block/blk-rq-qos.h

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-rq-qos.h`
- Purpose: types and inline wrappers for rq_qos registration and invocation.
- Important symbols/configuration: `enum rq_qos_id`, `struct rq_wait`, `struct rq_qos`, `struct rq_qos_ops`, `struct rq_depth`, and inline wrappers like `rq_qos_throttle()`, `rq_qos_track()`, `rq_qos_done()`, `rq_qos_merge()`, `rq_qos_done_bio()`.
- Dependencies: public block types, blk-mq, wait/atomic APIs, and debugfs attrs.
- Integration role: gives queues a linked-list extension point for QoS modules, while keeping fast-path call sites cheap via flag checks and inlines.
- Risks: wrappers intentionally gate some hooks differently; e.g. `rq_qos_done()` skips passthrough requests, while `rq_qos_done_bio()` must handle stacked-device cases where `BIO_QOS_*` flags survive on a queue without local QoS. Missing these distinctions can cause bad accounting or NULL dereferences.
- Study notes: read together with call sites in `blk-mq.c` and depth updates in `blk-settings.c` (`blk_set_queue_depth()`).
