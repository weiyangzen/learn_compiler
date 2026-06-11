# Research: sources/bpf-next/block/blk-mq.c

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-mq.c`
- Purpose: core implementation of Linux block multiqueue request handling. It owns request allocation, software/hardware queue mapping, dispatch, completion, timeout handling, queue freeze/quiesce, hotplug reactions, plug flushing, tag-set / hctx lifecycle, and queue creation/destruction.
- Important symbols/configuration: `blk_mq_submit_bio()`, `blk_mq_alloc_request*()`, `blk_mq_insert_request()`, `blk_mq_dispatch_rq_list()`, `blk_mq_start_request()`, `blk_mq_complete_request()`, `blk_mq_end_request*()`, `blk_mq_requeue_request()`, `blk_mq_timeout_work()`, `blk_mq_run_hw_queue*()`, `blk_mq_alloc_tag_set()`, `blk_mq_init_allocated_queue()`, `blk_mq_update_nr_hw_queues()`. Compile-time branches materially change behavior for `CONFIG_LOCKDEP`, `CONFIG_BLK_MQ_STACKING`, `CONFIG_BLK_CGROUP`, `CONFIG_BLK_RQ_ALLOC_TIME`, `CONFIG_SMP`.
- Dependencies: tightly coupled to `blk-mq.h`, scheduler hooks (`blk-mq-sched.h`), QoS hooks (`blk-rq-qos.h`), stats (`blk-stat.h`), runtime PM (`blk-pm.h`), crypto, integrity, zone/flush handling, SRCU/RCU, CPU hotplug, softirq, and tag allocator helpers declared elsewhere.
- Integration role: this is the central execution path between `bio` submission and low-level driver `mq_ops` (`queue_rq`, `queue_rqs`, `complete`, `timeout`, `poll`). It also mediates optional elevator, rq_qos, PM, stats, flush, polling, and shared-tag fairness.
- Risks: extremely concurrency-sensitive. Correctness depends on queue freeze depth, `q_usage_counter` lifetime, request refcounts, shared-tag active request accounting, explicit memory barriers around STOPPED/restart and waitqueue registration, and special handling for passthrough, flush, polled, zoned, cloned, and scheduler-tagged requests. Reconfiguration (`nr_hw_queues`, CPU hotplug) has fallback paths that must preserve mappings and avoid UAF.
- Study notes: read in layers: `bio -> rq allocation`, `rq insert/plug`, `dispatch/tag/budget`, `start/completion`, then lifecycle (`tag_set`, `hctx`, `ctx`, CPU hotplug). The `__blk_mq_run_dispatch_ops()` wrapper in the header is key for understanding RCU/SRCU execution context.
