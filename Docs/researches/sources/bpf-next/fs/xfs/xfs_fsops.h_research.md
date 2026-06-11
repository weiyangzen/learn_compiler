# Research: sources/bpf-next/fs/xfs/xfs_fsops.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_fsops.h`
- Declares growfs, reserve-block, shutdown, and AG metadata reservation interfaces.
- Integration role is straightforward: it exposes the fs-wide operational entrypoints used by ioctl and mount/unmount code.
- Study note: the header reflects that `xfs_fsops.c` is global-control logic, not per-inode/per-AG data-path code.
