# Research: sources/bpf-next/net/sched/sch_fq_codel.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_fq_codel.c`
Purpose: implements `fq_codel`, combining stochastic flow hashing, DRR-style scheduling between flows, and CoDel AQM within each flow.

- Main state is `struct fq_codel_sched_data`: optional filter block, `flows[]`, `backlogs[]`, `flows_cnt`, DRR `quantum`, `memory_limit`, `drop_batch_size`, CoDel params/stats, and `new_flows`/`old_flows` lists.
- Classification uses `fq_codel_classify()`: explicit classid in `skb->priority`, tc filter result, or fallback hash. Each slot in `flows[]` is a stochastic flow bucket rather than exact per-flow tracking.
- Enqueue adds to a flow-local FIFO and per-flow backlog, activates empty flows onto `new_flows`, stores skb `truesize` in CoDel control block memory accounting, and enforces both packet limit and memory limit. Overflow handling uses `fq_codel_drop()`, which linearly scans for the fattest flow and drops up to `drop_batch_size` packets from it.
- Dequeue uses deficit-based selection between `new_flows` and `old_flows`, then delegates intra-flow dropping/marking to `codel_dequeue()` via `dequeue_func()` and `drop_func()`.
- Configuration is in `fq_codel_change()`: queue limits, target/interval, ECN, flow count, quantum, CE-threshold controls, batch size, and memory limit. Flow count is immutable once storage is allocated.
- Risks: overflow drop is intentionally O(number of flows), so stress behavior trades CPU for better fairness. `fq_codel_dump_class_stats()` walks per-flow skb chains under lock to compute queue length; it is inspection-only but not cheap. Memory and qlen trims in `change()` can drop buffered traffic immediately.
- Study notes: compare its DRR list handling with `sch_hhf.c`; this file is also a useful bridge between qdisc code and reusable CoDel helpers from `net/codel*.h`.
