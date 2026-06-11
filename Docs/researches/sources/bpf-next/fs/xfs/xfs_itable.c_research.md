# Research: sources/bpf-next/fs/xfs/xfs_itable.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_itable.c`
- Purpose: bulk inode enumeration backend for `bulkstat` and `inumbers` ioctls.
- Important symbols: `xfs_bulkstat_one_int` fetches and formats one inode; `xfs_bulkstat_one` and `xfs_bulkstat` wrap it for single/batch scans; `xfs_inumbers` and `xfs_inumbers_walk` export inode allocation-chunk summaries; `xfs_bulkstat_to_bstat` and `xfs_inumbers_to_inogrp` translate v5 data to legacy ABI.
- Integration/dependencies: built on `xfs_iwalk` and `xfs_inobt_walk`, with empty transactions used so recursive buffer locking can catch btree cycles safely during iteration.
- Risks: cursor progression is user-visible ABI. The code advances `startino` even when skipping private/internal/missing inodes, but preserves the cursor on unexpected errors so userspace can retry and see the same fault. Idmapped mounts are explicitly rejected.
- Study notes: `want_metadir_file` plus the `XFS_IBULK_METADIR` flag exposes only minimal metadata-directory information for scrub-related tooling instead of full inode details.
