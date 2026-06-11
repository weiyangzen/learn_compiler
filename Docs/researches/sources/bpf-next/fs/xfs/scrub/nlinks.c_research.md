# Research: sources/bpf-next/fs/xfs/scrub/nlinks.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/nlinks.c`
- Purpose: implements live link-count scrub for the whole XFS filesystem in two phases: collect observed parent/backref/child counts into shadow state, then compare those observations against live inode `i_nlink` values.
- Important symbols: `xchk_setup_nlinks`, `xchk_nlinks_setup_scan`, `xchk_nlinks_collect`, `xchk_nlinks_compare`, `xchk_nlinks_live_update`, and `xchk_nlinks_update_incore`; `careful_add` saturates counters at `U32_MAX` to preserve comparison semantics even if precision is lost.
- Dependencies/integration: relies on `xfarray` sparse storage for per-inode `struct xchk_nlink`, `xchk_iscan` for full-inode walks plus “already scanned” tracking, `xfs_dir_hook_*` for live dirent updates, `xchk_dir_walk` / `xchk_xattr_walk` for forward links and parent pointers, and scrub transaction helpers that switch between empty and real transactions during long scans.
- Risks/study notes: correctness depends heavily on incomplete-scan handling and abort propagation; hook failures call `xchk_iscan_abort`, and many paths force `XFS_SCRUB_OFLAG_INCOMPLETE` to prevent repair from consuming partial data. Locking is subtle: scanner uses inode ILOCK/IOLOCK while live updates serialize on `xnc->lock`, and parent-pointer-enabled filesystems change how `..` backrefs are counted.
