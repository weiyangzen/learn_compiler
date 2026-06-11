# Research: sources/bpf-next/fs/xfs/libxfs/xfs_exchmaps.h

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_exchmaps.h`
- Purpose: public internal header for mapping-exchange operations, defining in-core intent state, request parameters, flag partitions, and function entry points.
- Important symbols/configuration: `struct xfs_exchmaps_intent` carries resumable deferred state; `__XFS_EXCHMAPS_INO2_SHORTFORM` is an internal-only cleanup flag; `XFS_EXCHMAPS_PARAMS` defines user-supplied flag mask; `struct xfs_exchmaps_req` contains caller inputs plus estimator outputs (`ip*_bcount`, `ip*_rtbcount`, `resblks`, `nr_exchanges`); `xfs_exchmaps_whichfork` and `xfs_exchmaps_reqfork` select data vs attr fork from flags.
- Dependencies: relies on externally defined flag bits such as `XFS_EXCHMAPS_ATTR_FORK`, `XFS_EXCHMAPS_SET_SIZES`, and `XFS_EXCHMAPS_INO1_WRITTEN`; tied to transaction/inode types and the intent cache lifecycle.
- Integration role: this is the API boundary between callers that want to exchange mappings and the implementation in `xfs_exchmaps.c`.
- Risks: flag layering matters: callers must only pass logged/public flags, while implementation may add internal flags in the high bit; estimator output fields must be zero-initialized by callers before use.
- Study notes: read this header before the `.c` file to understand which fields are caller contract versus internal continuation state.
