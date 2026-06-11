# Research: sources/bpf-next/fs/hfsplus/brec.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/brec.c`
- Purpose: HFS+ B-tree record mutation layer, analogous to classic HFS but adapted for big keys and the attributes tree.
- Important symbols: `hfs_brec_keylen()` treats attribute-tree index keys as variable-sized and validates `recoff`; `hfs_brec_insert()/remove()` pack/unpack record payloads; `hfs_bnode_split()` computes split points using descriptor/offset-table sizes instead of hard-coded constants; `hfs_brec_update_parent()` and `hfs_btree_inc_height()` maintain separators and root height.
- Dependencies/integration: built on `hfs_bnode_*`, `__hfs_brec_find(..., hfs_find_rec_by_key)`, and tree flags like `HFS_TREE_VARIDXKEYS`/`HFS_TREE_BIGKEYS`. Used by catalog, extents, and attributes mutations.
- Risks/study notes: compared with classic HFS, this code is more defensive about record offsets and uses 16-bit on-disk key lengths directly. Parent-key rewrite logic still depends on exact packed layout, including the 4-byte child pointer preceding moved separator data.
