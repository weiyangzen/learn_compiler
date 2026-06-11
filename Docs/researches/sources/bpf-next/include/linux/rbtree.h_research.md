# Research: sources/bpf-next/include/linux/rbtree.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rbtree.h`
Core red-black tree API plus a set of higher-level helpers for cached roots, linked roots, insertion, lookup, and iteration. The main study points are ownership of comparison/search logic by callers, the RCU-aware variants like `rb_find_rcu()`/`rb_link_node_rcu()`, and helpers such as `rb_add*` and `rb_find_add*`; risks are caller-managed synchronization, false negatives under concurrent RCU rotations, and side-link maintenance for linked trees.
