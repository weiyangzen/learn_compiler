# Research: sources/bpf-next/fs/xfs/scrub/repair.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/repair.c`
Purpose: common online-repair infrastructure for transaction rolling, deferred-work completion, reservation sizing, AG/rtgroup cursor setup, quota/superblock helpers, inode extent-count fixes, and root-finding for damaged AG btrees. Key integration points are `xrep_attempt`, `xrep_roll_ag_trans`, `xrep_defer_finish`, `xrep_calc_ag_resblks`, `xrep_ag_btcur_init`, `xrep_find_ag_btree_roots`, `xrep_metadata_inode_forks`, and `xrep_setup_xfbtree`; risks/study notes: much of the file exists to preserve AG header locks and verifier expectations across transaction rolls, reservation estimates are worst-case and intentionally coarse, and repair paths explicitly account for quota-state drift and alternate per-AG btree heights during tree swaps.
