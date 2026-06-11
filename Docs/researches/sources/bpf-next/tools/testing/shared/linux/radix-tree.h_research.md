# Research: sources/bpf-next/tools/testing/shared/linux/radix-tree.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/radix-tree.h`
Purpose: radix-tree shim that adds verbose tracing around RCU frees. Important symbols: extern `kmalloc_verbose/test_verbose`, `trace_call_rcu()`, `printv()`, and macro override of `call_rcu`. Dependencies/integration: wraps kernel `radix-tree.h` and relies on userspace RCU plus `offsetof(struct radix_tree_node, rcu_head)`. Risks/study notes: overriding `call_rcu` changes free timing observability for tests; important if debugging allocator reuse.
