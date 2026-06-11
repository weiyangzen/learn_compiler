# Research: sources/bpf-next/fs/xfs/scrub/rcbag_btree.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/rcbag_btree.c`
- Purpose: implements the in-memory btree backing `rcbag`, including cursor allocation, key/record ordering, verification, sizing, and CRUD wrappers.
- Important symbols: `rcbagbt_mem_cursor`, `rcbagbt_mem_init`, `rcbagbt_lookup_eq`, `get_rec`, `update`, `insert`, plus the `xfs_btree_ops`/`xfs_buf_ops` tables and cache init/destroy functions.
- Dependencies/integration: built on generic XFS mem-btree infrastructure (`xfbtree`, `xfs_btree_mem`, `xfs_btree_alloc_cursor`) with a custom magic (`RCBAG_MAGIC`) and CRC-less in-memory verifier path.
- Risks/study notes: ordering compares only `startblock` then `blockcount`; `refcount` is payload, not part of the key. Cursor cache sizing depends on `rcbagbt_maxlevels_possible`, so incorrect max-level math would affect memory layout correctness.
