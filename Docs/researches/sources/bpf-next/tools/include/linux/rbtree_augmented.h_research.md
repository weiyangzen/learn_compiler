# Research: sources/bpf-next/tools/include/linux/rbtree_augmented.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/rbtree_augmented.h`
Purpose: augmented-rbtree layer for maintaining subtree-derived metadata during rotations/erase/insert.

Important symbols/configuration: `struct rb_augment_callbacks`, `rb_insert_augmented*()`, `rb_erase_augmented*()`, macros `RB_DECLARE_CALLBACKS` and `RB_DECLARE_CALLBACKS_MAX`. Internal color helpers (`RB_RED`, `rb_set_parent_color`, `__rb_change_child`) expose the packed parent/color representation.

Dependencies/integration: builds directly on `linux/rbtree.h`; balancing internals are external (`__rb_insert_augmented`, `__rb_erase_color`). Callers must compute/update augmentation before insert and provide rotate/copy/propagate callbacks.

Risks/study notes: most of the file is explicitly “implementation details”; consumers should only depend on callbacks and public wrappers. Erase logic is intricate and mutates tree links with `WRITE_ONCE`, so augmentation bugs typically come from incorrect callback semantics, not this wrapper API.
