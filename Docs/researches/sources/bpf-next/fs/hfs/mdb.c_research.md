# Research: sources/bpf-next/fs/hfs/mdb.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/mdb.c`
- Purpose: mount-time MDB loading, validation, bitmap/B-tree initialization, and MDB/bitmap commit/teardown.
- Important symbols: `hfs_mdb_get()` discovers the partition/session, sets block size, parses the primary MDB, loads the allocation bitmap, opens extent/catalog B-trees, and enforces read-only fallback on suspicious metadata; `hfs_mdb_commit()` writes dirty MDB, alternate MDB, and bitmap data; `is_hfs_cnid_counts_valid()` checks count overflows.
- Dependencies/integration: drives the whole filesystem bring-up in `super.c`, using `hfs_part_find()`, `hfs_btree_open()`, NLS setup, and delayed writeback hooks. It owns the authoritative copy of mutable global volume counts.
- Risks/study notes: mount logic rewrites the MDB uncleanly-unmounted bits immediately on writable mount, so early failures matter. Alternate MDB handling is best-effort; absent backup MDB only warns, but later overflow-file growth depends on `HFS_FLG_ALT_MDB_DIRTY`.
