# Research: sources/bpf-next/tools/include/linux/rbtree.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/rbtree.h`
Purpose: userspace copy of the kernel rbtree API for `tools/`, exposing node/root types, traversal, insertion helpers, and cached-leftmost variants.

Important symbols/configuration: `struct rb_node`, `struct rb_root`, `struct rb_root_cached`, `rb_parent()`, `RB_EMPTY_*`, `rb_link_node()`, `rb_add*()`, `rb_find*()`, `rb_for_each`. Parent pointer and color share `__rb_parent_color` low bits, so alignment is ABI-relevant.

Dependencies/integration: relies on `linux/kernel.h`/`linux/stddef.h` for `container_of`, `READ_ONCE`, `bool`; core balancing/traversal is external (`rb_insert_color`, `rb_erase`, `rb_next`, etc.), so this header is only the inline/public side.

Risks/study notes: ordering semantics depend on caller-supplied comparators; duplicate handling differs between `rb_add`, `rb_find_add`, `rb_find_first`. Postorder safe iteration explicitly does not tolerate tree reordering like `rb_erase()` on the current node.
