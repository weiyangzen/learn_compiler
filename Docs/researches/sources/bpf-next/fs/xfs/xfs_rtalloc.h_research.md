# Research: sources/bpf-next/fs/xfs/xfs_rtalloc.h

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_rtalloc.h`
- Purpose: public internal header for realtime allocator/growfs/mount APIs and non-RT stubs.
- Important symbols: `xfs_rtmount_readsb`, `xfs_rtmount_init`, `xfs_rtmount_inodes`, `xfs_growfs_rt`, `xfs_rtalloc_reinit_frextents`, `xfs_growfs_check_rtgeom`, `xfs_rtallocate_rtgs`.
- Configuration: `CONFIG_XFS_RT` switches between real declarations and stubbed behavior; non-RT builds return `-ENOSYS` or no-op depending on the call.
- Dependencies: mount/trans types and growfs request struct.
- Integration role: exposes the realtime subsystem to mount, growfs, and block-mapping code while isolating compile-time feature removal.
- Risks: the non-RT macro for `xfs_rtmount_inodes` appears intended as a stub but references `mp` inside the macro body even though the parameter name is `m`; that is a notable visible typo risk in the disabled-config path.
- Study notes: good place to confirm which realtime services are optional and which callers expect graceful stubs.
