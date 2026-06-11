# Research: sources/bpf-next/fs/hfs/brec.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/brec.c`
- Purpose: low-level HFS B-tree record mutation layer. It computes record/key sizes, inserts/removes records, splits nodes, updates parent separator keys, and grows tree height.
- Important symbols: `hfs_brec_lenoff()` reads offset-table entries from the end of a node; `hfs_brec_keylen()` handles fixed vs variable index keys and `HFS_TREE_BIGKEYS`; `hfs_brec_insert()` and `hfs_brec_remove()` rewrite offset tables plus packed record payloads; `hfs_bnode_split()` halves a full node and rewires sibling links; `hfs_btree_inc_height()` creates a new root.
- Dependencies/integration: relies on `hfs_bnode_*` page-backed node I/O/move/copy helpers, `__hfs_brec_find()` search state, and `struct hfs_find_data` carrying current key/record offsets. It is the mutation core used by catalog and extent operations.
- Risks/study notes: many invariants are manual and layout-sensitive: record offsets grow downward from `node_size`, data grows upward from offset 14, and parent updates assume the first record’s key is the node separator. Error handling includes `panic()` paths for unexpected full-node conditions, so malformed state can escalate hard.
