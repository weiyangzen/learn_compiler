# Research: sources/bpf-next/include/linux/rcupdate.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rcupdate.h`
Primary RCU API header covering read-side locking, callback/grace-period primitives, pointer publication/dereference rules, lockdep assertions, `kfree_rcu` helpers, and config-specific behavior for preemptible, tasks, lazy, nocb, and strict modes. The most important study points are the distinction between `rcu_assign_pointer()` and `RCU_INIT_POINTER()`, the different read-lock flavors, the `rcu_dereference*_check()` family, and the documented blocking/context rules; risks are pervasive because misuse often compiles cleanly but breaks memory ordering, lifetime safety, or context constraints.
