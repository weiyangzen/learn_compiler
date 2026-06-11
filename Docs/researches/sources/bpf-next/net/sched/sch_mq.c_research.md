# Research: sources/bpf-next/net/sched/sch_mq.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_mq.c`
- Purpose: implements `mq`, a classful multiqueue root qdisc that creates one child qdisc per TX queue and mostly delegates queueing to them.
- Important symbols/config: `mq_offload()`, `mq_init_common()`, `mq_attach()`, `mq_dump_common()`, `mq_select_queue()`, `mq_graft()`, exported helpers for reuse by other code.
- Core flow: `mq_init_common()` validates root + multiqueue device, allocates `priv->qdiscs`, and creates one child qdisc per hardware TX queue; `mq_attach()` grafts those qdiscs onto device queues and drops the temporary array.
- Dependencies: per-queue netdevice APIs (`netdev_get_tx_queue`, `dev_graft_qdisc`), `ndo_setup_tc(..., TC_SETUP_QDISC_MQ, ...)`, qdisc offload dump helper, and child qdisc stats locking.
- Integration role: qdisc id `"mq"` acts as the canonical root scheduler for multiqueue NICs; class IDs map directly to queue numbers, and class ops expose graft/leaf/stats per queue.
- Risks: ownership of `priv->qdiscs` changes after `attach`; stats dumping locks every child qdisc and aggregates mixed lockless/locked stats; only valid on multiqueue root devices.
- Study notes: `mq` is structurally simple; the main value is understanding the exported helpers reused by related multiqueue schedulers.
