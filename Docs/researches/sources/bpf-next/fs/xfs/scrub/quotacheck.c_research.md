# Research: sources/bpf-next/fs/xfs/scrub/quotacheck.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/quotacheck.c`
- Purpose: implements live quotacheck by scanning every inode, accumulating shadow quota counters, and comparing them against live dquots while tracking concurrent quota updates.
- Important symbols: `xchk_setup_quotacheck`, `xqcheck_collect_inode`, `xqcheck_collect_counts`, `xqcheck_mod_live_ino_dqtrx`, `xqcheck_apply_live_dqtrx`, `xqcheck_compare_dquot`, `xqcheck_setup_scan`, `xchk_quotacheck`.
- Dependencies/integration: uses one `xfarray` per active quota type, a `rhashtable` keyed by transaction id to shadow per-transaction dqtrx deltas, `xfs_dqtrx_hook_*` to observe both delta creation and commit, and `xchk_iscan` to ignore inodes not yet scanned.
- Risks/study notes: like nlink scrub, incomplete-dataset handling is central. The two-stage hook model is subtle: one hook records per-tx deltas for already-scanned inodes, and the second applies or discards them when the transaction outcome is known.
