# Research: sources/bpf-next/fs/xfs/libxfs/xfs_refcount_btree.c

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount_btree.c`
- Purpose: defines the refcount btree geometry, cursor ops, block allocation/free rules, verifier hooks, staged-tree commit, and reserve sizing.
- Important symbols: `xfs_refcountbt_ops`, `xfs_refcountbt_init_cursor`, `xfs_refcountbt_{alloc,free}_block`, `xfs_refcountbt_verify`, `xfs_refcountbt_compute_maxlevels`, `xfs_refcountbt_calc_reserves`, `xfs_refcountbt_commit_staged_btree`.
- Key implementation points: keys are ordered by encoded startblock only; high keys are computed as `start + blockcount - 1`; blocks are metadata-reserved AG allocations near the refcountbt area; verifier requires reflink support and checks per-AG level limits.
- Dependencies: generic btree framework, AGF accounting/logging, allocator helpers, AG health reporting, refcount header encoding (`xfs_refcount_encode_startblock`).
- Integration role: supplies the btree backend used by `xfs_refcount.c`; mount code uses its maxlevel/size computations for geometry and reservations; repair/rebuild paths use staged commit.
- Risks: ordering depends on encoded startblock, so shared vs CoW domain separation is implicit in the high bit; bad level accounting in AGF/perag would break verification; reserve estimation must leave enough room for tree growth during updates.
- Study notes: compare `init_key_from_rec`, `init_high_key_from_rec`, and `cmp_key_with_cur` to see the exact search key; the verifier paths show what on-disk corruption XFS treats as fatal.
