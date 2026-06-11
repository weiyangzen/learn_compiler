# Research: sources/bpf-next/include/uapi/linux/blkpg.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/blkpg.h`
Purpose: UAPI for block partition table editing through the `BLKPG` ioctl.

Important symbols/configuration: `BLKPG` ioctl number, top-level request struct `blkpg_ioctl_arg`, operation constants `BLKPG_ADD_PARTITION`/`DEL_PARTITION`/`RESIZE_PARTITION`, field-size constants `BLKPG_DEVNAMELTH`/`BLKPG_VOLNAMELTH`, and payload struct `blkpg_partition`.

Dependencies/integration: Includes `<linux/compiler.h>` and `<linux/ioctl.h>`; `blkpg_ioctl_arg` uses `void __user *data`, making this explicitly a userspace-pointer passing interface.

Risks: `long long` offsets/lengths are ABI-significant and require correct byte sizing across architectures. The comments say `devname` and `volname` are unused/ignored, so applications should not build behavior around them. Pointer-bearing ioctl structs need compat handling outside this header.

Study notes: Model it as a two-level ioctl: `blkpg_ioctl_arg` selects an operation and points at an operation-specific payload such as `blkpg_partition`.
