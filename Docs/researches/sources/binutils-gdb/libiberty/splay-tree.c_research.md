# Research: sources/binutils-gdb/libiberty/splay-tree.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/splay-tree.c`
- Purpose: generic splay-tree container with lookup, insert, remove, min/max, predecessor/successor, traversal, and configurable allocation/deallocation hooks.
- Important symbols/config: rotation helpers `rotate_left`/`rotate_right`; `splay_tree_splay`; nonrecursive `splay_tree_delete_helper` and `splay_tree_foreach_helper`; constructors `splay_tree_new*`; convenience comparators for ints, pointers, and strings; `splay_tree_delete_pointers`.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `splay-tree.h`, `xmalloc` helpers, `strcmp`, `free`. Integration point is a reusable intrusive-ish associative structure with caller-supplied key/value ownership policy. Risks: delete helper temporarily repurposes `node->key` as a next pointer, traversal/init code is not synchronized, `splay_tree_compare_ints` truncates to `int`, and `remove` preserves BST order but does not rebalance beyond the initial splay.
