# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.h`
Purpose: public API and node definition for the uSNIc interval tree helper. It exposes the generated interval-tree primitives plus higher-level set operations.

Important symbols: `struct usnic_uiom_interval_node`, with embedded `rb_node`, `list_head`, `start/last`, cached `__subtree_last`, `ref_cnt`, and `flags`. Public helpers are `usnic_uiom_insert_interval()`, `usnic_uiom_remove_interval()`, `usnic_uiom_get_intervals_diff()`, and `usnic_uiom_put_interval_set()`.

Dependencies/integration: includes `<linux/rbtree.h>` and assumes the generated symbols from `INTERVAL_TREE_DEFINE` exist in the C file. The comments document ownership: callers freeing `removed`/`diff_set` nodes is part of the contract.

Risks/study notes: this header defines behavior in comments that the C file depends on, especially sorted diff results and caller-managed frees. It is a small ABI surface for the uSNIc memory-mapping subsystem.
