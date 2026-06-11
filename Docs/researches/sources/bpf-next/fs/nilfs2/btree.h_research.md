# Research: sources/bpf-next/fs/nilfs2/btree.h

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/btree.h`
- Purpose/integration: defines the in-memory path structure and sizing macros for NILFS B-tree nodes/root layout.
- Key symbols/deps: `struct nilfs_btree_path` stores current node buffer, sibling buffer, child index, pointer allocation/end requests, change-key context, and a per-level rebalance callback. Macros compute root/node capacities and minimum fill levels from `NILFS_BMAP_SIZE` and node size.
- Risks/study notes: layout macros are ABI-relevant because they define how many key/pointer pairs fit on disk. `nilfs_btree_path_cache` is external and required by `btree.c` path allocation.
