# Research: sources/bpf-next/fs/hfsplus/catalog.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/catalog.c`
- Purpose: HFS+ catalog key comparison, record construction, lookup by CNID, and catalog create/delete/rename operations.
- Important symbols: `hfsplus_cat_case_cmp_key()` and `hfsplus_cat_bin_cmp_key()` implement HFS+/HFSX lookup semantics; `hfsplus_cat_build_key()` and `_with_cnid()` build normal and thread keys; `hfsplus_cat_set_perms()` maps VFS inode flags/mode/uid/gid into on-disk permission records; `hfsplus_create_cat()/delete_cat()/rename_cat()` coordinate multi-record updates.
- Dependencies/integration: uses HFS+ Unicode conversion, B-tree mutation/search, hidden directory semantics, attributes-tree cleanup, and dirty marking for the catalog-tree inode plus touched directories/inodes.
- Risks/study notes: hardlink support is visible in record construction and rename/delete flows via special file type/creator and hidden-directory indirection. Thread records remain central; failures between thread and main-record updates are the primary consistency hazard.
