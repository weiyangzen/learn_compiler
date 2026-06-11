# Research: sources/bpf-next/fs/jfs/jfs_discard.h

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_discard.h`
- Purpose: discard support declarations. It exposes `jfs_issue_discard()` and `jfs_ioc_trim()`.
- Dependencies/integration/risk: thin interface used by ioctl and allocator code. No logic here; the main value is showing the discard API boundary inside JFS.
