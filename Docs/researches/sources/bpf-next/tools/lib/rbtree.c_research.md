# Research: sources/bpf-next/tools/lib/rbtree.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/rbtree.c`
Purpose: userspace copy of Linux red-black tree core algorithms, including insertion, deletion, iteration, replacement, and postorder traversal. Important symbols: `__rb_insert()`, `____rb_erase_color()`, exported APIs like `rb_insert_color()`, `rb_erase()`, `rb_first()/rb_next()`, and augmentation callback plumbing via `struct rb_augment_callbacks`. Dependencies/integration: depends on `linux/rbtree_augmented.h` and `linux/export.h`; this is foundational utility code reused by tools that want kernel-style balanced trees in userspace. Risks/study notes: lockless-lookup guarantees depend on the documented `WRITE_ONCE()` discipline and avoiding temporary loops; augmentation correctness is delegated to caller-supplied callbacks.
