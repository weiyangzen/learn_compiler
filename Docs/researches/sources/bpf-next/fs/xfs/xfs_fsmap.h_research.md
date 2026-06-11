# Research: sources/bpf-next/fs/xfs/xfs_fsmap.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_fsmap.h`
- Defines the internal fsmap key/record structures and declares `xfs_ioc_getfsmap`.
- Important fields are block-based `fmr_offset`/`fmr_length` in `struct xfs_fsmap` and the daddr/rmap hybrid fields in `struct xfs_fsmap_irec`.
- Integration role is the private ABI between ioctl front-end and backend walkers. Study note: unlike userspace `fsmap`, these structures store filesystem-block units internally.
