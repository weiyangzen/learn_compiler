# Research: sources/bpf-next/block/blk-mq-debugfs.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-debugfs.c`
- Purpose: debugfs surface for request queues, hardware contexts, software contexts, tags, schedulers, and rq-qos instances.
- Important symbols: `blk_mq_debugfs_attr`, `blk_mq_debugfs_queue_attrs[]`, `blk_mq_debugfs_hctx_attrs[]`, `blk_mq_debugfs_ctx_attrs[]`, `__blk_mq_debugfs_rq_show()`, `blk_mq_debugfs_register*()`.
- Exposed state: queue flags/state, `pm_only`, requeue list, zone write plugs, hctx state/flags/type/tags/dispatch/busy lists, ctx request lists, and per-request formatted dumps including op, flags, tags, and state.
- Write support: queue `state` accepts `run`, `start`, or `kick`, and refuses writes on dying queues to avoid use-after-free.
- Locking/integration: seq iterators take queue or hctx spinlocks as needed; some views take `elevator_lock`; debugfs registration asserts lock ordering against `debugfs_mutex`, `elevator_lock`, and `rq_qos_mutex`.
- Risks: diagnostic output races with live request transitions; `hctx_busy_show()` explicitly documents request state may change while iterating. Debugfs registration is conditional on parent directories already existing.
- Study notes: this file is best read as a catalog of observability hooks rather than core I/O logic.
