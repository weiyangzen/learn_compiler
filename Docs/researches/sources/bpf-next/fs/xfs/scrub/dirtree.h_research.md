# Research: sources/bpf-next/fs/xfs/scrub/dirtree.h

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dirtree.h`
- Purpose: shared data structures and declarations for directory-tree validation and repair.
- Core types: `struct xchk_dirpath_step` stores one upward parent-link step; `struct xchk_dirpath` stores one candidate parent chain and its outcome; `struct xchk_dirtree` stores scan-wide state, hook state, scratch buffers, recorded paths, and stale/aborted flags.
- Outcome model: `enum xchk_dirpath_outcome` spans scrub states (`SCANNING`, `DELETE`, `CORRUPT`, `LOOP`, `STALE`, `OK`) and repair-progress states (`DELETING`, `DELETED`, `ADOPTING`, `ADOPTED`).
- Evaluation summary: `struct xchk_dirtree_outcomes` counts bad/suspect/good paths and whether orphanage adoption is needed.
- Dependencies: tied to parent-pointer types, adoption helpers, directory hooks, `xfarray`, `xfblob`, inode bitmaps, and list management.
- Integration role: both scrub and repair sides share this state machine and path representation, which keeps loop detection and loop repair aligned.
- Risks/study notes: path steps are stored globally in sequential order and referenced by indices, so truncation/reset discipline matters; `scan_ino` exists specifically because hooks may outlive `sc->ip` references during teardown.
