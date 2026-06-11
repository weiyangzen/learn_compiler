# Research: sources/bpf-next/include/linux/rbtree_augmented.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rbtree_augmented.h`
Augmented-rbtree support layer that lets callers maintain subtree aggregates during inserts, erases, and rotations. Important symbols are `struct rb_augment_callbacks`, `rb_insert_augmented*`, `rb_erase_augmented*`, and the `RB_DECLARE_CALLBACKS*` templates; risk is that callback logic must preserve invariants exactly, and bugs are subtle because augmentation repair is woven into balancing logic.
