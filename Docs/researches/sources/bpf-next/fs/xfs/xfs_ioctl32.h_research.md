# Research: sources/bpf-next/fs/xfs/xfs_ioctl32.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_ioctl32.h`
- Purpose: packed compat ABI definitions and ioctl numbers for 32-bit XFS ioctl support.
- Important symbols: compat structs for `xfs_bstat`, `xfs_fsop_bulkreq`, handle requests, `swapext`, attrlist/attrmulti requests, `xfs_inogrp`, and some growfs/fsgeometry variants; compat ioctl numbers such as `XFS_IOC_FSBULKSTAT_32` and `XFS_IOC_SWAPEXT_32`.
- Integration/dependencies: consumed by `xfs_ioctl32.c` to translate 32-bit userspace requests into native kernel structs.
- Risks: every field offset is ABI. `__compat_packed` and the `BROKEN_X86_ALIGNMENT` split preserve historical layout on x86_64.
- Study notes: this header is effectively a binary contract layer; even seemingly redundant fields and packed padding are intentional.
