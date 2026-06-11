# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.c`
Purpose: interval-set management for uSNIc UIO mappings, built on Linux `INTERVAL_TREE_DEFINE` over `struct usnic_uiom_interval_node`. It computes uncovered subranges, inserts overlapping ranges by splitting/merging nodes, and decrements/removes ranges via reference counts.

Important symbols: `usnic_uiom_get_intervals_diff()`, `usnic_uiom_insert_interval()`, `usnic_uiom_remove_interval()`, `find_intervals_intersection_sorted()`, and the generated `usnic_uiom_interval_tree_*` API. Nodes carry `start`, `last`, `flags`, and `ref_cnt`; overlap matching can be filtered with `FLAGS_EQUAL(..., flag_mask)`.

Dependencies/integration: relies on Linux rbtree/list helpers, `interval_tree_generic.h`, and the node layout from the companion header. The implementation removes intersecting nodes from the tree, replaces them with split fragments, then reinserts the new pieces.

Risks/study notes: no locking is present, so callers must serialize tree access. The code allocates with `GFP_ATOMIC`, suggesting it may run in constrained contexts. `last + 1` arithmetic appears in multiple paths, so boundary behavior at maximum `unsigned long` deserves attention.
