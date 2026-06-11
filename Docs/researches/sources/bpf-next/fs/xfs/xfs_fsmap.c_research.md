# Research: sources/bpf-next/fs/xfs/xfs_fsmap.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_fsmap.c`
- Implements `GETFSMAP` querying over data/log/realtime devices, translating internal rmap/bnobt/rtbitmap records into generic `struct fsmap` output, including continuation keys and hole synthesis.
- Key pieces are the internal representations (`struct xfs_fsmap`, `struct xfs_fsmap_irec`, `struct xfs_getfsmap_info`), owner translation helpers, and per-device backends (`datadev_rmapbt`, `datadev_bnobt`, `logdev`, `rtdev_rtbitmap`, `rtdev_rmapbt`). Dependencies include rmap/refcount/bnobt cursors, AG/rtgroup iteration, privilege checks for rmap-backed visibility, and repeated userspace copyout buffering.
- Risks are in continuation semantics and synthetic-gap correctness: low-key bumping differs for shareable vs unshareable mappings, device numbering changes when RT is internal, and counting mode vs record mode have different behaviors. Study note: start with `xfs_ioc_getfsmap` and then `xfs_getfsmap`; most helpers exist to preserve ordering and pagination guarantees.
