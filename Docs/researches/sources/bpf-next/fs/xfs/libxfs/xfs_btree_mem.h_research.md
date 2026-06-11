# Research: sources/bpf-next/fs/xfs/libxfs/xfs_btree_mem.h

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_btree_mem.h`
- Purpose: declarations and small helpers for in-memory btree addressing and the `struct xfbtree` state container.
- Important symbols:
  - Addressing: `xfbno_t`, `xfbno_to_daddr`, `xfs_daddr_to_xfbno`, `XFBNO_BLOCKSIZE`, `XFBNO_BBSHIFT`, `XFBNO_BBSIZE`.
  - State: `struct xfbtree` with `target`, `highest_bno`, `owner`, `root`, `nlevels`, `maxrecs`, `minrecs`.
  - Conditional API under `CONFIG_XFS_BTREE_IN_MEM`, including `xfbtree_verify_bno`.
- Dependencies/configuration:
  - Entire usable API is feature-gated by `CONFIG_XFS_BTREE_IN_MEM`; otherwise `xfbtree_verify_bno(...)` hard-fails.
  - Uses xmbuf sizing constants, so its block numbering is tied to the memory-buffer layer.
- Integration role:
  - Defines the private state consumed by `xfs_btree.c` when `bc_ops->type == XFS_BTREE_TYPE_MEM`.
  - Provides the block-number translation layer between generic btree pointers and xmbuf disk addresses.
- Risks:
  - The block-number math assumes xmbuf block size and BB shift alignment stay consistent.
  - `owner` and `target` must be initialized by callers before `xfbtree_init`.
- Study notes:
  - This header is mostly about address-space adaptation: the generic engine still thinks in terms of btree blocks and daddrs.
