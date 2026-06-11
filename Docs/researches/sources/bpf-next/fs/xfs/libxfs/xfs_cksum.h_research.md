# Research: sources/bpf-next/fs/xfs/libxfs/xfs_cksum.h

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_cksum.h`
- Purpose: low-level CRC32c helpers for XFS metadata buffers whose checksum field lives inside the protected buffer.
- Important symbols:
  - Seed/finalization: `XFS_CRC_SEED`, `xfs_end_cksum`.
  - Verification path: `xfs_start_cksum_safe`, `xfs_verify_cksum`.
  - Update path: `xfs_start_cksum_update`, `xfs_update_cksum`.
- Dependencies/configuration:
  - Depends on `crc32c` and endian helpers.
  - Assumes the checksum field is a 32-bit little-endian value stored inside the buffer payload.
- Integration role:
  - Used indirectly by btree buffer helpers such as `xfs_buf_update_cksum` / `xfs_buf_verify_cksum` that `xfs_btree.c` calls for fsblock/agblock CRC maintenance.
- Risks:
  - `xfs_start_cksum_update` mutates the buffer temporarily and therefore requires exclusive access.
  - Correctness depends on passing the exact checksum offset; wrong offsets silently checksum the wrong byte ranges.
- Study notes:
  - The split between “safe verify without modifying buffer” and “fast update by zeroing field in place” is the key design choice here.
