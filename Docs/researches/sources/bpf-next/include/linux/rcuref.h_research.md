# Research: sources/bpf-next/include/linux/rcuref.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/rcuref.h`
Purpose: RCU-oriented reference counting API that tolerates races between readers and teardown better than plain `refcount_t`. It defines state bands (`RCUREF_MAXREF`, `RCUREF_RELEASED`, `RCUREF_DEAD`, `RCUREF_NOREF`) and inline fastpaths for get/put.

Important symbols/config: `rcuref_init()` stores `cnt - 1`, so the internal counter is “references minus one”; `rcuref_read()` maps dead/released states back to visible zero. `rcuref_get()` uses `atomic_add_negative_relaxed` and falls back to `rcuref_get_slowpath()`, while `rcuref_put()` / `rcuref_put_rcusafe()` funnel through `__rcuref_put()` with release ordering and slowpath handoff.

Dependencies/integration: depends on atomics, lockdep (`RCU_LOCKDEP_WARN`), preemption control, and `rcu_read_lock_held()`. `rcuref_put()` disables preemption so callers outside RCU-safe contexts still avoid grace-period races.

Risks/study notes: semantics are not interchangeable with `refcount_t`; the “released/dead/saturated” bands are part of correctness, and the “safe to free now” contract differs between `rcuref_put_rcusafe()` and `rcuref_put()`.
