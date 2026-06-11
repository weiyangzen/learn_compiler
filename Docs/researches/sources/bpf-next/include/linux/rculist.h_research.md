# Research: sources/bpf-next/include/linux/rculist.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rculist.h`
Large collection of RCU-safe doubly-linked-list and hlist mutation/traversal primitives. Study should focus on the writer-side helpers (`list_add_rcu`, `list_del_rcu`, splice/replace variants), reader-side traversal macros for RCU/SRCU/BH/lockless cases, and the comments spelling out lifetime/freeing rules; major risks are mixing incompatible deletion styles, failing to defer frees past a grace period, and traversing without the required protection.
