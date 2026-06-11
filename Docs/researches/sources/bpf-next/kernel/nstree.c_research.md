# Research: sources/bpf-next/kernel/nstree.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/nstree.c`
- Purpose: global namespace indexing layer providing per-type trees, a unified tree, owner-scoped trees, ordered list traversal, and the `listns` syscall.
- Important symbols: `ns_tree_node_add/del`, `__ns_tree_add_raw()`, `__ns_tree_remove()`, `ns_tree_lookup_rcu()`, `__ns_tree_adjoined_rcu()`, `__ns_tree_gen_id()`, `SYSCALL_DEFINE4(listns, ...)`.
- Data structures and locking: each root keeps both an rbtree and an order-mirrored list; `ns_tree_lock` is a seqlock for writers and retrying RCU readers, with guard macros for writer and exclusive-reader sections.
- Dependencies: `proc_ns_operations` ownership callbacks, `ns_get_unless_inactive()`, user-copy helpers, current namespace visibility helpers, and namespace type constants.
- Integration role: supports lookup by globally unique namespace ID, owner-based enumeration, and paginated listing from either the unified namespace space or a single type.
- Risks and study notes: list iteration drops and reacquires RCU around `put_user()`, so it pins returned namespaces via temporary refs (`legitimize_ns()`). The API assumes `ns_id` uniqueness across all namespace types.
