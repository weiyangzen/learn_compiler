# Research: sources/bpf-next/include/linux/rcutiny.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/rcutiny.h`
Purpose: Tiny RCU implementation header for single-CPU/minimal configurations. It provides reduced versions of grace-period state tracking, quiescent-state reporting, and hotplug/stall helpers.

Important symbols/config: `struct rcu_gp_oldstate` carries only `rgos_norm`, and `NUM_ACTIVE_RCU_POLL_FULL_OLDSTATE` is only 2 versus Tree RCU’s 4. Many functions are trivial wrappers or no-ops (`cond_synchronize_rcu()`, `rcu_needs_cpu()`, hotplug hooks), reflecting the single-CPU model.

Dependencies/integration: uses `HZ`, task context-switch hooks, and `rcu_tasks_qs(current, preempt)` from broader RCU/task-RCU code. It exports the same API surface as tree RCU so higher layers can compile against a common interface.

Risks/study notes: many semantics are intentionally degenerate here; when comparing behavior with `rcutree.h`, avoid assuming stall detection, virtualization hooks, or hotplug behavior are equivalent.
