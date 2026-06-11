# Research: sources/bpf-next/fs/xfs/libxfs/xfs_shared.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_shared.h`
Purpose: shared declarations and common constants used by kernel and userspace libxfs, especially verifier ops, btree ops, transaction flags, and inode geometry.

Important symbols/configuration:
- Declares global `xfs_buf_ops` for many metadata formats, including RT-specific ones: `xfs_rtsb_buf_ops`, `xfs_rtrefcountbt_buf_ops`, `xfs_rtrmapbt_buf_ops`.
- Declares global `xfs_btree_ops` for runtime type testing, including `xfs_rtrmapbt_ops`, `xfs_rtrmapbt_mem_ops`, `xfs_rtrefcountbt_ops`.
- Inline classifiers (`xfs_btree_is_rtrmap`, `xfs_btree_is_rtrefcount`, etc.) support generic btree code paths.
- Transaction flags and SB mod field constants live here, including `XFS_TRANS_RTBITMAP_LOCKED` and `XFS_TRANS_SB_RGCOUNT`.
- `struct xfs_ino_geometry` centralizes cached inode-allocation geometry.

Dependencies/integration:
- This header is the glue layer letting userspace and kernel share verifier/btree identities and transaction metadata conventions.
- RT-group support adds new verifier and btree op symbols into this common namespace.

Risks:
- Because many subsystems compare operation tables by address, maintaining single global `xfs_btree_ops` instances is semantically important.
- Shared header status means layout/enum changes can affect both kernel and libxfs consumers.

Study notes:
- The addition of RT-specific buf/btree ops here shows those formats are first-class shared metadata types, not just mount-local constructs.
