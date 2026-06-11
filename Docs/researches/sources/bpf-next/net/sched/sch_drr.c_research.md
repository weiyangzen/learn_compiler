# Research: sources/bpf-next/net/sched/sch_drr.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_drr.c`
- Purpose: classful Deficit Round Robin scheduler that serves child class qdiscs fairly according to per-class quantum.
- Important symbols/config: `drr_class` stores per-class qdisc, deficit, quantum, stats, and rate estimator; `drr_sched` stores active class list, classifier block, and class hash. `drr_change_class()` creates/updates classes from `TCA_DRR_QUANTUM`; `drr_enqueue()` classifies and enqueues into child qdisc; `drr_dequeue()` runs the DRR loop over `active`.
- Dependencies: class hash helpers from `sch_api.c`, tc filter block/classifier APIs, child qdisc creation with default `pfifo`, estimator helpers, and generic qdisc stats/backlog functions.
- Integration role: fully classful qdisc with `change/delete/find/graft/leaf/walk/tcf_block` ops, so it is a representative consumer of the `sch_api.c` class-management layer.
- Risks: active-list membership must track child emptiness correctly; `drr_qlen_notify()` only removes from active list and assumes parent notifications are accurate; classification can return filter actions like stolen/shot; per-class deficit and estimator updates are partially lockless.
- Study notes: trace `drr_classify()` and the active-list lifecycle (`cl_is_active`, `drr_enqueue`, `drr_dequeue`, `drr_qlen_notify`) to understand how classful qdiscs cooperate with the generic API.
