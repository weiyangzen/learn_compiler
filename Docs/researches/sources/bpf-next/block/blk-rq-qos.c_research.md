# Research: sources/bpf-next/block/blk-rq-qos.c

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-rq-qos.c`
- Purpose: generic infrastructure for block request QoS modules: throttling, tracking, merge notifications, completion notifications, and adaptive queue-depth helpers.
- Important symbols/configuration: `rq_wait_inc_below()`, `rq_qos_wait()`, `rq_depth_calc_max_depth()`, `rq_depth_scale_up()`, `rq_depth_scale_down()`, `rq_qos_add()`, `rq_qos_del()`, `rq_qos_exit()`, plus the `__rq_qos_*` chain walkers.
- Dependencies: driven by `struct rq_qos` / `rq_qos_ops` from the header, queue freezing via blk-mq, waitqueues, atomics, and queue flags.
- Integration role: supplies a composable linked-list of QoS policies attached to a queue; blk-mq submission/issue/requeue/completion sites call into this chain.
- Risks: `rq_qos_wait()` is race-heavy; it relies on wake function token acquisition, explicit waitqueue removal ordering, and cleanup callbacks to avoid leaked inflight tokens or stuck waiters. QoS add/del freeze the queue to guarantee no in-flight I/O while mutating the chain.
- Study notes: separate the file into two concerns: callback fan-out (`__rq_qos_*`) and waiting/depth control (`rq_wait`, `rq_depth`). The latter is policy-neutral infrastructure reused by concrete QoS implementations.
