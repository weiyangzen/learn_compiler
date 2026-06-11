# Research: sources/bpf-next/fs/hfs/catalog.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/catalog.c`
- Purpose: HFS catalog B-tree record construction and catalog operations for create, lookup-by-CNID, delete, and rename/move.
- Important symbols: `hfs_cat_build_key()` builds parent-id + Mac name keys; `hfs_cat_build_record()` and `hfs_cat_build_thread()` create on-disk file/dir/thread records; `hfs_cat_keycmp()` implements HFS lexical ordering using `hfs_strcmp()`; `hfs_cat_create()/delete()/move()` orchestrate multi-record updates.
- Dependencies/integration: depends on `hfs_find_*` and `hfs_brec_*` for B-tree search/mutation, `hfs_asc2mac()` for name encoding, and inode-level metadata updates (`i_size`, ctime/mtime, dirtying). `hfs_correct_next_unused_CNID()` scans catalog leaf nodes backward to repair `next_id`.
- Risks/study notes: create/delete are multi-step and partially roll back on failure; thread records and main catalog records must stay paired. The CNID repair path trusts leaf ordering and validates key/entry lengths while traversing raw records, so corruption can surface here first.
