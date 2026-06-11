# Research: sources/bpf-next/fs/xfs/scrub/dqiterate.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dqiterate.c`
- Purpose: iterator over quota records that merges on-disk quota-file mappings with incore dquot cache state so scrub/repair can visit all relevant dquots efficiently.
- Cursor state: `xchk_dqiter_init` seeds `struct xchk_dqiter` with scrub context, dqtype, quota inode, next id, and an invalid cached mapping.
- Mapping logic: `xchk_dquot_iter_revalidate_bmap` refreshes the cached data-fork extent covering the current dquot id, keyed by `if_seq`; `xchk_dquot_iter_advance_bmap` skips holes to the next real extent.
- Cache logic: `xchk_dquot_iter_advance_incore` finds the next incore dquot id via the quota radix tree, which matters when repair has removed on-disk mappings but cached dquots still exist.
- Iteration API: `xchk_dquot_iter` chooses the minimum of next on-disk and next incore ids, fetches the dquot with `xfs_qm_dqget`, advances `cursor->id`, and returns `1`, `0`, or negative errno.
- Dependencies: quota inode lookup, quota layout parameters (`qi_dqperchunk`), data-fork bmap lookups, radix-tree dquot cache, and transaction-safe inode map locking.
- Integration role: this is a lower-level traversal primitive for scrub/repair code operating on quota metadata without having to understand sparse quota files or cache-vs-disk divergence.
- Risks/study notes: the iterator assumes monotonic ids and a valid quota file layout; several `ASSERT`-guarded corruption checks reflect that holes/mappings beyond `XFS_DQ_ID_MAX` are expected end conditions, while unexpected gaps inside a supposedly covering mapping are corruption.
