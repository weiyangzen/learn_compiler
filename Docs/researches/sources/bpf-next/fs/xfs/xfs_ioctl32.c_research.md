# Research: sources/bpf-next/fs/xfs/xfs_ioctl32.c

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_ioctl32.c`
- Purpose: 32-bit compatibility translation layer for XFS ioctls on kernels with differing userspace/kernel ABI layouts.
- Important symbols: `xfs_compat_ioc_fsbulkstat` mirrors legacy bulkstat semantics with compat pointers; `xfs_fsbulkstat_one_fmt_compat` and `xfs_fsinumbers_fmt_compat` emit compat layouts; `xfs_compat_handlereq_copyin` and compat attrlist/attrmulti helpers translate handle-based interfaces; `xfs_file_compat_ioctl` dispatches compat commands.
- Integration/dependencies: bridges `xfs_ioctl32.h` packed structs to native XFS helpers, with special handling for `CONFIG_X86_X32_ABI` where pointer sizes are compat but data layouts are native.
- Risks: ABI correctness is the whole point here. Copyin/copyout field order, packing, and pointer translation must exactly match historical userspace expectations. The code duplicates some native bulkstat logic, so semantic drift is a maintenance risk.
- Study notes: `BROKEN_X86_ALIGNMENT` gates extra translation for x86_64 alignment/padding mismatches. `xfs_ioctl32_bstat_copyin` is particularly ABI-sensitive and worth close auditing.
