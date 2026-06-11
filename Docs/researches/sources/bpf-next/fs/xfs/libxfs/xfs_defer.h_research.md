# Research: sources/bpf-next/fs/xfs/libxfs/xfs_defer.h

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_defer.h`
- Purpose: type definitions and API for the deferred-operations framework.
- Important symbols: `struct xfs_defer_pending`, `struct xfs_defer_op_type`, `struct xfs_defer_resources`, `struct xfs_defer_capture`, pause flag `XFS_DEFER_PAUSED`, helper `xfs_defer_add_item`, and the exported defer-type descriptors.
- Dependencies: consumed by all deferred-work producers and by recovery code; relies on transaction, inode, buffer, and log-item types defined elsewhere.
- Integration role: the callback table in `xfs_defer_op_type` is the plug-in boundary between the generic engine and concrete work types such as bmap, rmap, refcount, extfree, attr, and exchmaps.
- Risks: implementers must supply consistent callback behavior, especially for `finish_item`, `recover_work`, and `relog_intent`. Resource limits (`XFS_DEFER_OPS_NR_INODES`, `XFS_DEFER_OPS_NR_BUFS`) are architectural constraints, not soft hints.
- Study notes: this header is best read alongside `xfs_defer.c`; it defines the protocol but not the sequencing rules. The pause/unpause API explains how deferred items can intentionally survive multiple rolls.
