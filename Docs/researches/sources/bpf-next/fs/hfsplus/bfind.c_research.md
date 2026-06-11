# Research: sources/bpf-next/fs/hfsplus/bfind.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/bfind.c`
- Purpose: HFS+ B-tree search framework with pluggable record-selection strategies and an extra validated catalog-read helper.
- Important symbols: `hfs_find_init()/exit()` allocate temporary key buffers and lock `tree_lock` with a tree-specific lockdep subclass; `hfs_find_1st_rec_by_cnid()` and `hfs_find_rec_by_key()` are comparator strategies; `__hfs_brec_find()` and `hfs_brec_find()` walk within a node and down the tree; `hfsplus_brec_read_cat()` validates catalog record size by type.
- Dependencies/integration: generic search is reused across catalog, extents, and attributes trees. It depends on `hfs_brec_lenoff()/keylen()`, `hfs_bnode_read()`, and tree comparator callbacks selected at open time.
- Risks/study notes: cursor fields in `struct hfs_find_data` are populated even for partial matches, so callers must interpret `record`/`entrylength` together with return codes. `hfsplus_brec_read_cat()` is a key hardening layer against malformed variable-sized thread records.
