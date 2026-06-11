# Research: sources/bpf-next/fs/xfs/xfs_iwalk.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iwalk.h`
- Purpose: public API for inode and inobt walking.
- Important symbols: `xfs_iwalk_fn`, `xfs_inobt_walk_fn`, `xfs_iwalk`, `xfs_iwalk_threaded`, `xfs_inobt_walk`, and the `XFS_IWALK_SAME_AG` flag.
- Integration/dependencies: used by bulkstat/inumbers and any XFS code needing filesystem-wide inode traversal.
- Risks: callback return conventions are part of the control flow contract; `-ECANCELED` is reserved as a caller-driven early-stop signal.
- Study notes: the API surface is deliberately small, with most complexity hidden in the cache-and-restart implementation in `xfs_iwalk.c`.
