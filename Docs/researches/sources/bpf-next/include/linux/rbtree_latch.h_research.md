# Research: sources/bpf-next/include/linux/rbtree_latch.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rbtree_latch.h`
Latched dual-copy rbtree for unconditional lockless lookup, built from two trees plus a `seqcount_latch_t`. The key API is `latch_tree_insert()`, `latch_tree_erase()`, and `latch_tree_find()` with `struct latch_tree_ops`; main risks are strict writer serialization requirements, inability to guarantee stable iteration, and the need for an RCU quiescent state before node reuse/free.
