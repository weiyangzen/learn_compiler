# Research: sources/bpf-next/include/linux/interval_tree_generic.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/interval_tree_generic.h`
- Purpose: macro template for generating type-specific augmented interval-tree implementations.
- Important symbols/config: `INTERVAL_TREE_DEFINE(...)` emits insert/remove/search/iteration functions and uses `RB_DECLARE_CALLBACKS_MAX` for subtree augmentation. The macro contract requires caller-supplied accessors/field names for node type, rb link, endpoint type, start/last accessors, and subtree-max field.
- Dependencies/integration/risks/study notes: depends on `linux/rbtree_augmented.h`; integration is compile-time code generation for subsystems needing custom interval types. Risks are mostly macro misuse: wrong inclusive-end semantics, incorrect `ITSUBTREE` field, or inconsistent `ITSTART/ITLAST` ordering will silently break search invariants. Good study target for understanding leftmost-match and O(1) root fast-path rejection.
