# Research: sources/bpf-next/fs/xfs/libxfs/xfs_symlink_remote.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_symlink_remote.c`
Purpose: handles remote symlink storage, including header formatting/verification for CRC filesystems, reading/writing targets, and truncating remote symlink blocks.

Important symbols/configuration:
- `xfs_symlink_blocks` computes block count using payload size after header overhead.
- `xfs_symlink_hdr_set` and `xfs_symlink_hdr_ok` encode/check per-block symlink headers on CRC-enabled filesystems.
- `xfs_symlink_verify` plus `xfs_symlink_buf_ops` provide on-disk buffer verification including UUID, owner, offset/size, LSN, and checksum.
- `xfs_symlink_local_to_remote` converts an inline symlink payload into a remote buffer image.
- `xfs_symlink_remote_read`, `xfs_symlink_write_target`, `xfs_symlink_remote_truncate` are the core I/O/update paths.
- `xfs_symlink_shortform_verify` validates in-memory inline symlink payloads.

Dependencies/integration:
- Uses extent mapping helpers (`xfs_bmapi_read`, `xfs_bmapi_write`, `xfs_bunmapi`) plus buffer I/O and transaction logging.
- Feature split is simple: non-CRC filesystems store raw payloads without per-block headers; CRC filesystems attach verifiable headers.
- Health reporting marks `XFS_SICK_INO_SYMLINK` on verification or structural failures.

Risks:
- Header verification couples owner, offset, and byte count to buffer contents; any mapping mismatch or stale owner trips corruption handling.
- `xfs_symlink_shortform_verify` requires a terminating NUL immediately after `size`, so callers must ensure buffer sizing is exact.
- Remote truncate assumes `xfs_bunmapi` actually frees all mappings; failure to set `done` is treated as corruption.

Study notes:
- Remote symlink blocks are self-describing only on CRC filesystems.
- The code deliberately treats inline and remote symlink encodings as separate verified formats, with conversion handled explicitly.
