# Research: sources/bpf-next/include/net/sch_generic.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sch_generic.h`
- Purpose: core traffic control/qdisc classifier header; defines queue disciplines, class operations, classifier ops, statistics helpers, offload hooks, and many fast-path inlines.
- Important symbols: `struct Qdisc`, `struct Qdisc_ops`, `struct Qdisc_class_ops`, `struct tcf_proto_ops`, `struct tcf_chain`, `struct tcf_block`, `struct qdisc_skb_cb`, `struct mini_Qdisc`, plus state/flag enums such as `TCQ_F_*`, `QDISC_STATE_*`, `TCF_PROTO_OPS_DOIT_UNLOCKED`.
- Dependencies/integration: ties together netdevice TX queues, rtnetlink, generic stats, BPF/flow offload, RCU, per-CPU accounting, and optional hardware offload (`CONFIG_NET_SCHED`, `flow_setup_cb_t`).
- Risks: this header exposes heavy concurrency semantics in inline code: lockless qdiscs, `seqlock` vs root lock, memory barriers in `qdisc_run_begin/end()`, per-CPU stats vs shared stats, deferred frees, and RCU dereferences. Small flag mistakes can break queue accounting or scheduling correctness.
- Study notes: treat `Qdisc` as both policy object and queue container. The most valuable reading paths are: enqueue/dequeue/stat helpers, qdisc lifecycle APIs, then classifier/block structures. Many inline helpers encode invariants more clearly than external docs.
