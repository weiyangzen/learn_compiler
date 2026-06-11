# Research: sources/bpf-next/fs/xfs/scrub/health.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/health.h`
- Purpose: exports health-mask lookup, scrub result propagation, cursor dropping, and “looks zapped” helpers.
- Important symbols: `xchk_health_mask_for_scrub_type`, `xchk_update_health`, `xchk_ag_btree_del_cursor_if_sick`, `xchk_mark_healthy_if_clean`, `xchk_file_looks_zapped`, `xchk_health_record`.
- Dependencies/integration: lightweight API surface for the rest of scrub.
- Risks/study notes: semantics are subtle because some helpers are only meaningful after scrub flags have been set.
