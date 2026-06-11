# Research: sources/bpf-next/fs/xfs/scrub/rcbag.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/rcbag.c`
- Purpose: provides a multiset-like “refcount bag” of rmap extents, backed by an in-memory btree and used to track overlap/refcount state.
- Important symbols: `rcbag_init`, `rcbag_add`, `rcbag_next_edge`, `rcbag_remove_ending_at`, `rcbag_count`, `rcbag_dump`; internal `nr_items` counts total inserted items, not unique keys.
- Dependencies/integration: uses `rcbagbt_*` cursor helpers over `xfbtree`, committing or canceling xfbtree transaction state alongside the caller’s XFS transaction.
- Risks/study notes: key identity is `(startblock, blockcount)` only; repeated identical rmaps increment `rbg_refcount` instead of inserting duplicates. `rcbag_next_edge` and `remove_ending_at` assume bag state is internally ordered and consistent; unexpected missing records escalate to `-EFSCORRUPTED`.
