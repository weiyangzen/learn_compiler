# Research: sources/bpf-next/fs/hfs/bfind.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/hfs/bfind.c`
- Purpose: search/navigation helpers for HFS B-trees.
- Important symbols/config: `hfs_find_init()/hfs_find_exit()` allocate per-search buffers and lock the appropriate tree mutex, `__hfs_brec_find()` performs in-node binary search, and `hfs_brec_find()/read()/goto()` traverse from root to leaf and then move between records.
- Dependencies/integration/risk/study notes: depends on `hfs_bnode_*` primitives and tree-specific `keycmp`; visible risks are strict validation of key lengths and node layout with `-EINVAL`/`-EIO` on inconsistency, plus lock ownership living inside `hfs_find_data`, so callers must always pair `init`/`exit`.
