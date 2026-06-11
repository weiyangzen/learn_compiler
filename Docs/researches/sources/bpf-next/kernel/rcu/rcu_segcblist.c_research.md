# Research: sources/bpf-next/kernel/rcu/rcu_segcblist.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/rcu_segcblist.c`
Purpose: implementation of segmented RCU callback lists, separating callbacks by readiness/grace-period stage while preserving counts and barrier safety.

Important symbols/configuration: simple-list helpers `rcu_cblist_*`; segmented-list operations `rcu_segcblist_init()`, `enqueue()`, `entrain()`, `extract_done_cbs()`, `extract_pend_cbs()`, `insert_*()`, `advance()`, `accelerate()`, and `merge()`. Length accounting uses either atomic or plain updates depending on `CONFIG_RCU_NOCB_CPU`.

Dependencies: `rcu_segcblist.h`, CPU hotplug locking for `merge()`, and heavy use of `READ_ONCE`/`WRITE_ONCE` plus explicit memory barriers.

Integration role: core queueing primitive for RCU callback management in tree/SRCU/tasks configurations that need segmented callback tracking (`CONFIG_RCU_NEED_SEGCBLIST`). It feeds callback invocation, grace-period waiting, offload, and `rcu_barrier()` correctness.

Risks: the `->len` field ordering is critical; the long comment on `rcu_segcblist_add_len()` explains why 0->1 and 1->0 transitions must be fully ordered relative to `rcu_barrier()`. Segment-tail pointer surgery in `advance()` and `accelerate()` is subtle and easy to break if segment invariants are not preserved.

Study notes: understand the segment model first: done, wait, next-ready, next. Then read `enqueue()`, `advance()`, and `accelerate()` together. `entrain()` is special-purpose for barrier-style callbacks, not normal GP assignment.
