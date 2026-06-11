# Research: sources/bpf-next/include/linux/srcu.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/srcu.h`
- Purpose / key symbols / deps: top-level Sleepable RCU API. It selects tiny/tree backend, defines init variants, read-flavor constants, dereference helpers, all read-side entry/exit variants (`normal`, `fast`, `fast_updown`, `nmisafe`, tracing-safe), synchronization/polling APIs, lockdep integration, and lock-guard constructors. Depends heavily on `rcupdate.h`, workqueues, `rcu_segcblist.h`, and config gates such as `CONFIG_TINY_SRCU`, `CONFIG_TREE_SRCU`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_NEED_SRCU_NMI_SAFE`, and `CONFIG_PROVE_RCU`.
- Integration / risks / study notes: the most important visible rule is flavor discipline: a given `srcu_struct` must be initialized for the flavor being used, and some flavors cannot mix. Risks are context constraints (same-context unlock for normal flavor, RCU-watching requirement for fast flavors, NMI restrictions for updown paths) and the fact that lockdep coverage differs between tracing/notrace helpers.
