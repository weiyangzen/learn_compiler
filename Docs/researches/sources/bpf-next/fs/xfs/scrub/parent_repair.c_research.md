# Research: sources/bpf-next/fs/xfs/scrub/parent_repair.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/parent_repair.c`
- Purpose: repairs directory parent relationships: legacy mode reconstructs `..`, parent-pointer mode rebuilds the full parent-pointer xattr set in a tempfile and atomically swaps attr forks.
- Important symbols: `xrep_setup_parent`, `xrep_parent_scan_dirtree`, `xrep_parent_live_update`, `xrep_parent_replay_updates`, `xrep_parent_copy_xattrs`, `xrep_parent_finalize_tempfile`, `xrep_parent_rebuild_tree`, `xrep_parent_set_nondir_nlink`.
- Dependencies/integration: combines findparent scanning, live dirent hooks, temp-file exchange (`xrep_tempexch`, `xrep_xattr_swap`), orphanage adoption, xattr salvage/replay via `xfarray`/`xfblob`, and final non-directory nlink repair based on rebuilt parent pointers.
- Risks/study notes: this file has the densest concurrency story in the group. It intentionally drops/reacquires locks and transactions during long scans and attr-copy flushing, detects stale parent-pointer updates via `saw_pptr_updates`, and may restart xattr copying without opportunistic flushes if live updates race with salvage.
