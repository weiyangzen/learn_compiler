# Research: sources/bpf-next/fs/xfs/xfs_itable.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_itable.h`
- Purpose: shared in-memory request model and callback types for bulk inode enumeration.
- Important symbols: `struct xfs_ibulk` carries mount, idmap, user buffer, cursor, counts, and walk flags; `XFS_IBULK_NREXT64` and `XFS_IBULK_METADIR` control output behavior; `xfs_ibulk_advance` updates buffer pointers and uses `-ECANCELED` as a full-buffer sentinel.
- Integration/dependencies: common contract between ioctl frontends, compat formatting code, and the walkers in `xfs_itable.c`.
- Risks: `-ECANCELED` is overloaded intentionally as “buffer full”, so callers must treat it specially.
- Study notes: this header explains why bulkstat/inumbers formatters are callback-based instead of returning arrays directly.
