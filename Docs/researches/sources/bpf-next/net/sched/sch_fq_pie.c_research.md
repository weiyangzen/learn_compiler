# Research: sources/bpf-next/net/sched/sch_fq_pie.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_fq_pie.c`
Purpose: implements `fq_pie`, combining stochastic per-flow queueing with PIE-based early-drop/ECN control per flow.

- Main structures are `struct fq_pie_flow` and `struct fq_pie_sched_data`; each flow tracks PIE variables, backlog, qlen, deficit, and FIFO chain, while qdisc-wide state keeps flow tables, new/old flow lists, PIE parameters, memory accounting, stats, and an adaptation timer.
- Classification mirrors `fq_codel`: direct classid, tc filter, else hash. Enqueue runs PIE admission via `pie_drop_early()`, with optional ECN marking when drop probability is below `ecn_prob`, then enqueues into the chosen flow and activates it on `new_flows`.
- Dequeue is DRR-based over `new_flows`/`old_flows`; each dequeued packet updates backlog, memory, per-flow state, and `pie_process_dequeue()`.
- `fq_pie_timer()` periodically walks flows in chunks of up to 2048 and updates their PIE probabilities under qdisc/root lock. The timer re-arms according to `tupdate` and uses `flows_cursor` to amortize work across rounds.
- Netlink configuration in `fq_pie_change()` covers packet limit, number of flows, target, update interval, alpha/beta, quantum, memory limit, ECN knobs, byte mode, and dequeue-rate estimator. Flow count cannot be changed after allocation.
- Risks: periodic timer work is stateful and only partial per invocation, so debugging transient behavior requires tracking `flows_cursor`. Memory-limit handling is advisory before enqueue and actual tail drop still happens via standard qlen trimming paths. `fq_pie_reset()` frees queued skbs but does not visibly zero backlog/qlen fields in each flow here, relying on reinit paths.
- Study notes: this file is the PIE counterpart to `fq_codel`; compare how each AQM integrates with the same round-robin flow scheduler idea.
