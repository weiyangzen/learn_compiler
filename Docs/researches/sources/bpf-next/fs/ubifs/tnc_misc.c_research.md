# Research: sources/bpf-next/fs/ubifs/tnc_misc.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/tnc_misc.c`
- Purpose: shared TNC support code: tree traversals, binary zbranch search, subtree destruction, znode loading from flash, and generic leaf-node reads.
- Key symbols/config: traversal helpers `ubifs_tnc_levelorder_next()`, `ubifs_tnc_postorder_first()`, `ubifs_tnc_postorder_next()`, search helper `ubifs_search_zbranch()`, destruction helpers `ubifs_destroy_tnc_subtree()`/`ubifs_destroy_tnc_tree()`, load/read helpers `read_znode()`, `ubifs_load_znode()`, `ubifs_tnc_read_node()`.
- Dependencies/integration: used by shrinker, lookup/mutation code, and commit/teardown paths; validates on-flash index nodes using node reads plus per-branch hash checks; reads leaf nodes through write-buffer aware I/O when needed.
- Risks: `read_znode()` performs strict structural validation of branch bounds, key types, key ordering, and per-type target lengths, so mount/replay failures can originate here; clean-znode counters are updated on load/destroy and assertions assume those totals stay consistent.
- Study notes: znode allocation uses `kzalloc()` rather than a slab because znode size depends on superblock fanout; traversal helpers explicitly ignore the leaf-node cache and operate only on znode topology.
