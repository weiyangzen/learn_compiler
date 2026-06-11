# Research: sources/bpf-next/tools/include/linux/rcu.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/rcu.h`
Purpose: minimal stub RCU/lockdep header for `tools/` userspace builds.

Important symbols/configuration: global `rcu_scheduler_active`; always-true `rcu_lockdep_current_cpu_online()` / `rcu_is_cpu_idle()`, always-false `rcu_is_watching()`, and pointer assignment macros `rcu_assign_pointer` / `RCU_INIT_POINTER`.

Dependencies/integration: no includes here; intended to satisfy kernel-style code compiled in userspace without full RCU machinery.

Risks/study notes: semantics are deliberately fake. Code that depends on real grace periods, watcher state, or ordering guarantees beyond plain assignment will not be modeled accurately.
