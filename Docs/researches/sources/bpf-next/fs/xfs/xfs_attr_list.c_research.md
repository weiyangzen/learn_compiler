# Research: sources/bpf-next/fs/xfs/xfs_attr_list.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_attr_list.c`
- Purpose: enumerates inode attributes from shortform, single-leaf, or node/leaf btree storage into a caller-provided list/search callback, preserving hash-order cursor semantics.
- Important symbols: `xfs_attr_shortform_list`, `xfs_attr_node_list_lookup`, `xfs_attr_node_list`, `xfs_attr3_leaf_list_int`, `xfs_attr_leaf_list`, `xfs_attr_list_ilocked`, `xfs_attr_list`.
- Dependencies: attr shortform/leaf/node parsers, cursor struct `xfs_attrlist_cursor_kern`, transaction buffer reads, namespace/name validation, fork sickness reporting.
- Integration role: backend for `listxattr`-style operations and internal attr scans.
- Risks: cursor resynchronization is delicate; shortform listing has a sort fallback when buffer space is insufficient; corruption checks are pervasive and can mark attr fork sick; incomplete attrs are optionally skipped.
- Study notes: the shortform path is unusual because on-disk order is not hash order, so it synthesizes sortable records when pagination is needed.
