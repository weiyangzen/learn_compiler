# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr_remote.h

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_remote.h`
- Purpose: declarations for remote xattr value helpers plus a convenience max-blocks helper.
- Important symbols:
  - `xfs_attr3_rmt_blocks`, `xfs_attr3_max_rmt_blocks`.
  - Deferred-operation helpers `xfs_attr_rmtval_set_blk` and `xfs_attr_rmtval_find_space`.
  - Data-path helpers `xfs_attr_rmtval_get`, `set_value`, `invalidate`, `remove`.
- Dependencies:
  - Shared by top-level attr orchestration and leaf code.
- Integration role: exposes the remote-value subsystem as a separate layer from leaf metadata handling.
- Risks:
  - The header is minimal, so sequencing rules live in callers; e.g. `find_space` must precede block allocation and value write.
- Study notes:
  - Use this as the index for remote-value lifecycle: size calculation, allocation, write, invalidate, remove.
