# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr_remote.c

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_remote.c`
- Purpose: storage and retrieval of out-of-line xattr values stored in attribute-fork extents rather than inside leaf blocks.
- Important symbols/configuration:
  - `xfs_attr3_rmt_buf_space`, `xfs_attr3_rmt_blocks`: size math for remote values, including v5 header overhead.
  - `xfs_attr3_rmt_buf_ops` and verifier helpers: CRC/UUID/owner/block-offset validation for remote-value buffers.
  - Copy helpers: `xfs_attr_rmtval_copyout`, `xfs_attr_rmtval_copyin`.
  - Runtime ops: `xfs_attr_rmtval_get`, `xfs_attr_rmt_find_hole`, `xfs_attr_rmtval_set_value`, `xfs_attr_rmtval_invalidate`, `xfs_attr_rmtval_remove`.
  - Deferred helpers: `xfs_attr_rmtval_find_space`, `xfs_attr_rmtval_set_blk`.
- Dependencies:
  - Uses bmap mapping/allocation/unmap, raw buffer I/O, mount geometry, transaction state, and health-marking paths.
  - Called from leaf/node mutation paths in `xfs_attr.c` and `xfs_attr_leaf.c`.
- Integration role: decouples large value storage from attr metadata updates. Attr metadata records remote block location; this file performs the direct block I/O and extent lifecycle.
- Risks:
  - Remote attr buffers must never participate in normal metadata logging because max-sized buffers can exceed log-format assumptions; the file comment explains this explicitly.
  - Correctness depends on owner/offset/size/header checks per block, plus synchronous writes before clearing `XFS_ATTR_INCOMPLETE`.
  - `xfs_attr_rmtval_remove` is intentionally incremental and may return `-EAGAIN`; callers must preserve state and retry.
  - Error translation around `-ENODATA` to `-EIO` avoids confusion with “attribute not found”.
- Study notes:
  - The remote path is easiest to understand as two parallel concerns: extent management in the attr fork and per-block serialization/verification of value payloads.
  - `NULLCOMMITLSN` handling is important for log-recovery safety even though these buffers are not logged normally.
