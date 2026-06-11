# Research: sources/bpf-next/net/sched/sch_sfq.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sched/sch_sfq.c`
Purpose: implements the `sfq` qdisc, a stochastic fairness queue using hash-bucketed per-flow queues plus round-robin service with per-flow quantum.

Important symbols/configuration:
- `struct sfq_sched_data` is the core state: hash table `ht`, per-flow `slots`, depth chains `dep[]`, RED config `red_parms`, perturb timer, `quantum`, `limit`, `maxdepth`, `maxflows`.
- `SFQ_MAX_DEPTH`, `SFQ_MAX_FLOWS`, `SFQ_DEFAULT_HASH_DIVISOR` define hard scaling limits.
- `sfq_hash()` uses `skb_get_hash_perturb()` and a siphash key; `sfq_classify()` optionally overrides hash via tc filters.
- `sfq_enqueue()` handles RED marking/dropping, head-drop mode, per-flow queue limits, and global overlimit dropping via `sfq_drop()`.
- `sfq_dequeue()` enforces DRR-like service using `slot->allot` and `q->quantum`.

Dependencies:
- Heavy use of qdisc core (`pkt_sched.h`), tc classifier/block APIs, RED (`net/red.h`), skb list internals, timers, RCU.

Integration role:
- Registers `Qdisc_ops` as `"sfq"`, exposes class ops for bucket stats and filter block attachment, and periodically rehashes flows when perturbation is enabled.

Risks:
- Data structure is index-based, not pointer-based; invariants around `dep[]`, `ht[]`, `tail`, and `qlen` are easy to corrupt.
- `sfq_change()` updates limits/flags/timers but does not reallocate `ht`/`slots`; changed `divisor/maxflows` after init only alter logical limits.
- Rehash path manually preserves counters and can drop packets if no free slot or `maxdepth` is exceeded.

Study notes:
- Read `sfq_link()/sfq_unlink()/sfq_inc()/sfq_dec()` first; they maintain the depth buckets.
- Then trace `sfq_enqueue()` and `sfq_dequeue()` together to understand fairness and overlimit behavior.
- RED integration is per-slot backlog, not global queue backlog.
