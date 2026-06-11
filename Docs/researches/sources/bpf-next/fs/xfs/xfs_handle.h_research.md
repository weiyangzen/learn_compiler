# Research: sources/bpf-next/fs/xfs/xfs_handle.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_handle.h`
- Declares the handle-based ioctl helpers for attrs, filehandle lookup/open/readlink, single attr op dispatch, and getparents operations.
- Integration role is the private interface used by ioctl dispatch code.
- Study note: the API surface maps almost one-to-one with the major command groups implemented in `xfs_handle.c`.
