# Research: sources/bpf-next/fs/nilfs2/btree.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/btree.c`
- Purpose/integration: core NILFS B-tree block-mapping implementation. It handles lookup, contiguous lookup, insertion, deletion, conversion from direct mapping, dirty propagation, block assignment, GC-specific behavior, and dirty-node enumeration.
- Key symbols/deps: path management via `struct nilfs_btree_path`; node helpers such as `nilfs_btree_node_lookup()/insert()/delete()/move_left()/move_right()`; top-level ops like `nilfs_btree_insert()`, `nilfs_btree_delete()`, `nilfs_btree_propagate()`, `nilfs_btree_assign()`, `nilfs_btree_convert_and_insert()`. Depends heavily on `btnode`, `dat`, `alloc`, `bmap`, xarray/pagecache state, and VBN-vs-physical pointer mode (`NILFS_BMAP_USE_VBN`).
- Risks/study notes: many operations are multi-stage prepare/commit flows with rollback paths; errors like `-EINVAL` are used to signal metadata corruption. Readahead, sibling rebalance, root grow/shrink, and virtual-pointer propagation are the main state-machine areas worth tracing first.
