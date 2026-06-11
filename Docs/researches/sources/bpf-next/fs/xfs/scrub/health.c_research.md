# Research: sources/bpf-next/fs/xfs/scrub/health.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/health.c`
- Purpose: maps scrub results to XFS in-core health state, including setting/clearing sickness flags after scrub or repair.
- Important symbols/config: `enum xchk_health_group`, static `type_to_health_flag[]` mapping from `XFS_SCRUB_TYPE_*` to `XFS_SICK_*`, `xchk_update_health`, `xchk_mark_healthy_if_clean`, `xchk_file_looks_zapped`, `xchk_ag_btree_del_cursor_if_sick`, `xchk_health_record`.
- Dependencies/integration: central bridge between scrub state bits (`CORRUPT`, `XCORRUPT`, repair flags) and health APIs like `xfs_inode_mark_corrupt`, `xfs_group_mark_healthy`, `xfs_fs_mark_healthy`. Also coordinates with repair via `sc->sick_mask` and `sc->healthy_mask`.
- Risks/study notes: repair paths that rebuild multiple structures must update `sc->sick_mask` correctly or health clearing/setting will be incomplete. `xchk_ag_btree_del_cursor_if_sick` deliberately skips cross-reference cursors when health already says they are unusable.
