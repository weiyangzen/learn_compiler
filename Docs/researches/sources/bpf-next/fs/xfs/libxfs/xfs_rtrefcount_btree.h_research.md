# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtrefcount_btree.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtrefcount_btree.h`
Purpose: declares RT refcount btree APIs and defines memory-layout helpers for in-core and on-disk RT refcount root blocks.

Important symbols/configuration:
- `XFS_RTREFCOUNT_BLOCK_LEN` uses CRC-enabled btree long-block header size.
- Address helpers (`xfs_rtrefcount_rec_addr`, `xfs_rtrefcount_key_addr`, `xfs_rtrefcount_ptr_addr`) define in-memory block layout.
- `xfs_rtrefcount_droot_*` and `xfs_rtrefcount_broot_*` helpers encode dinode-root vs incore-root layouts.
- `xfs_rtrefcount_broot_space_calc` / `xfs_rtrefcount_droot_space_calc` compute exact root sizes for realloc/format/flush operations.
- Public prototypes cover cursor init, maxlevel/cache setup, reserve sizing, format/flush, and create.

Dependencies/integration:
- This header is consumed by mount geometry setup (`xfs_sb_mount_common`) and transaction reservation code to derive `m_rtrefc_mxr/mnr/maxlevels`.
- Layout helpers are ABI-relevant inside XFS because the root lives in inode data fork space.

Risks:
- Pointer placement depends on `maxrecs`; callers must pass the correct block size/level or all key/pointer math is wrong.
- A declared `xfs_rtrefcountbt_stage_cursor` prototype is present here but not implemented in the provided file subset.

Study notes:
- This header is mostly layout math; the C file supplies all policy and verification logic.
- The comment noting userspace use means these accessors are part of shared libxfs behavior, not just kernel-private convenience.
