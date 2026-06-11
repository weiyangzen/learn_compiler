# Research: sources/bpf-next/fs/xfs/xfs_attr_item.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_attr_item.c`
- Purpose: logged deferred extended-attribute intent/done machinery (`ATTRI`/`ATTRD`), including shared name/value storage, formatting for the log, deferred execution, recovery, and relogging.
- Important symbols: `xfs_attri_log_nameval_{alloc,get,put}` manage shared payloads; `xfs_attr_create_intent`, `xfs_attr_create_done`, `xfs_attr_finish_item`, `xfs_attr_recover_work`, `xfs_attr_relog_intent`; log recovery handlers `xlog_recover_attri_commit_pass2` and `xlog_recover_attrd_commit_pass2`; `xfs_attr_defer_add` adds deferred attr work.
- Dependencies: XFS defer framework, log item ops, attr state machines (`xfs_attr_set_iter`, `xfs_attr_init_*_state`), recovery iget helpers, parent-pointer feature checks, namespace/name/value validators.
- Integration role: makes xattr updates crash-replayable and resumable across transaction rolls.
- Risks: heavy validation burden because replay reconstructs work from log payloads; reference-counted payload sharing between intent items and deferred state is subtle; operation-specific field interpretation (`name_len` vs `old/new_name_len`) must stay consistent across format, replay, and validation.
- Study notes: the core abstraction is “deferred attr op + shared payload + redo log item”; parent-pointer ops are special cases throughout and worth tracking separately.
