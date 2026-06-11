# Research: sources/bpf-next/fs/xfs/libxfs/xfs_inode_fork.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_inode_fork.h`
Purpose: defines `struct xfs_ifork`, extent-count growth macros, and the public fork/iext API.

Important symbols/configuration:
- `struct xfs_ifork`: `if_bytes`, `if_broot`, `if_seq`, `if_height`, `if_data`, `if_nextents`, `if_broot_bytes`, `if_format`, `if_needextents`.
- Extent growth worst-case macros: `XFS_IEXT_*_CNT` values drive reservation calculations elsewhere.
- `xfs_iext_max_nextents`: max extent count depends on fork type and NREXT64 feature.
- Inlines for ondisk nextent decoding: `xfs_dfork_data_extents`, `xfs_dfork_attr_extents`, `xfs_dfork_nextents`.
- Cursor helpers and `for_each_xfs_iext` iterator macro.
- `xfs_need_iread_extents`: acquire-loads the deferred extent-read flag.

Dependencies:
- Shared with inode/fork/bmap code and ondisk dinode helpers.

Integration role:
- Canonical in-core fork abstraction used throughout XFS.
- Defines the contracts consumed by `xfs_iext_tree.c` and inode flush/load code.

Risks:
- `if_format` and `if_needextents` ordering is concurrency-sensitive.
- `for_each_xfs_iext` hides cursor motion; callers must not mutate the tree unsafely during iteration.

Study notes:
- Read this header before `xfs_iext_tree.c`; it explains the state fields that tree code mutates.
- The extent-count macros matter for reservation math and correctness under splits.
