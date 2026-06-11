# Research: sources/bpf-next/include/uapi/linux/f2fs.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/f2fs.h`
- Purpose: F2FS ioctl ABI for atomic/volatile writes, GC, defrag/move/flush, compression controls, resize, trim, and shutdown.
- Important symbols: `F2FS_IOC_*` family, shutdown flags, trim flags, `F2FS_IOPRIO_WRITE`, and the data structs `f2fs_gc_range`, `f2fs_defragment`, `f2fs_move_range`, `f2fs_flush_device`, `f2fs_sectrim_range`, `f2fs_comp_option`.
- Dependencies/integration/risk: small, struct-based ioctl contract over `<linux/types.h>` and `<linux/ioctl.h>`. Risk areas are ioctl semantic coupling to compression and atomic-write behavior not documented here, so this header alone is necessary but not sufficient for correct tooling.
