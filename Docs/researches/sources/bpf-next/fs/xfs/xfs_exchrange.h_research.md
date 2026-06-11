# Research: sources/bpf-next/fs/xfs/xfs_exchrange.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_exchrange.h`
- Declares the internal exchange-range state carrier `struct xfs_exchrange`, private flag bits, ioctl entrypoints, and small helper APIs for inode locking and resource estimation.
- Important symbols are `__XFS_EXCHANGE_RANGE_UPD_CMTIME1/2`, `__XFS_EXCHANGE_RANGE_CHECK_FRESH2`, and `XFS_EXCHANGE_RANGE_PRIV_FLAGS`; the struct stores both user-requested offsets/length/flags and file2 freshness metadata.
- Integration role is narrow: this header is the contract between ioctl/front-end code and lower-level exchange-map helpers. Study note: private flags live in the high bits, intentionally separated from UAPI flags.
