# Research: sources/bpf-next/lib/rbtree.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/rbtree.c`
- Purpose: core Linux red-black tree implementation, including augmented-tree hooks, iteration helpers, replacement, and postorder traversal.
- Important symbols: `rb_insert_color()`, `rb_erase()`, `__rb_insert()`, `____rb_erase_color()`, `rb_next()/rb_prev()`, `rb_replace_node[_rcu]()`, `rb_first_postorder()/rb_next_postorder()`, `rb_erase_linked()`.
- Dependencies: `<linux/rbtree_augmented.h>` for node macros, augmentation callbacks, and erase helper `__rb_erase_augmented()`.
- Integration role: foundational ordered-container primitive used widely across the kernel; this file supplies the balancing logic and exported traversal/update APIs.
- Risks: correctness depends on WRITE_ONCE discipline for child pointers to support lockless lookups; rotation/recolor code is dense and easy to misuse if callers violate insertion/linking preconditions.
- Study notes: insertion and deletion are structured around textbook cases, but optimized for inlining and optional augmentation; parent/color are packed into `__rb_parent_color`.
