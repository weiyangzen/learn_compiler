# Research: sources/bpf-next/fs/xfs/scrub/newbt.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/newbt.c`
- Purpose: shared staging/allocation engine for building replacement btrees during repair, including block reservation, bulk-load slack tuning, autoreap handling, and final cleanup.
- Important symbols: slack heuristic `xrep_newbt_estimate_slack`, initializers `xrep_newbt_init_ag` / `_inode` / `_metadir_inode` / `_bare`, reservation tracking `struct xrep_newbt_resv`, block allocation paths for AG/file repairs, reclaim path `xrep_newbt_free`, public commit/cancel APIs, and `xrep_newbt_claim_block` for bload callbacks.
- Dependencies/integration: built around `xfs_btree_bload`, allocation APIs, deferred frees/EFIs, per-AG reservations, fake-root staging structures, and scrub transaction lifecycle.
- Risks/study notes: allocation strategy changes when free space drops below 10%, preferring tightly packed btrees. Cleanup behavior differs depending on whether the new tree was committed. The code assumes repairs reserved the correct number of blocks, so large unused remainders are unexpected.
