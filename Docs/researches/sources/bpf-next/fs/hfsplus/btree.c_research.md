# Research: sources/bpf-next/fs/hfsplus/btree.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/btree.c`
- Purpose: HFS+ B-tree open/close/write plus node-allocation bitmap management and clump-size calculation.
- Important symbols: `hfsplus_calc_btree_clump_size()` derives on-disk tree growth units from volume size and file id; `hfs_btree_open()` validates header geometry/flags and selects the correct comparator for extents, catalog, or attributes trees; `hfs_bmap_*` functions manage the internal node bitmap with page-aware helpers `hfs_bmap_get_map_page()` / `hfs_bmap_test_bit()` / `hfs_bmap_clear_bit()`.
- Dependencies/integration: depends on `hfsplus_iget()` for special metadata files, HFSX case-sensitive flag handling, and the generic bnode/brec layers. It marks a tree read-only if the head-node map bit looks corrupt.
- Risks/study notes: comparator selection is mount-format sensitive: HFSX plus binary key type uses `hfsplus_cat_bin_cmp_key()`, otherwise casefolded compare is used and a superblock flag is set. Bitmap operations write B-tree header metadata immediately via `hfs_btree_write()`, so allocator correctness affects mount-time consistency.
