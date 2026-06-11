# Research: sources/bpf-next/include/linux/ns/nstree_types.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/ns/nstree_types.h`
- Purpose: supplies pure data structures for namespace indexing trees introduced in 2025.
- Important symbols/config: `struct ns_tree_root` combines an rbtree root and ordered list head; `struct ns_tree_node` gives each namespace a tree node plus list linkage; `struct ns_tree` adds `ns_id`, active refcount, nodes for unified/per-type/owner trees, and an owner-root tree.
- Dependencies/integration: depends on `rbtree` and `list`; intended to be embedded via `struct ns_common` for fast lookup plus ordered iteration.
- Risks/study notes: the comment says list order matches the rbtree order, so insertion/removal code elsewhere must preserve both structures consistently; multiple nodes per namespace means ownership/unified/per-type tree membership bugs can diverge.
