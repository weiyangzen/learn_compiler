# Research: sources/bpf-next/fs/xfs/libxfs/xfs_inode_buf.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_inode_buf.c`
Purpose: verifies inode cluster buffers, converts dinodes to/from in-core `xfs_inode`, and validates inode on-disk fields.

Important symbols/configuration:
- `xfs_inode_buf_verify`: per-dinode magic/version/unlinked-pointer verification; special readahead mode clears `XBF_DONE` and tags `-EIO` instead of hard-failing recovery.
- `xfs_inode_buf_ops`, `xfs_inode_buf_ra_ops`: buffer verifier tables for normal read/write vs readahead.
- `xfs_imap_to_bp`: maps an inode location to a read buffer with verifier attachment.
- Timestamp conversion: `xfs_inode_from_disk_ts`, `xfs_inode_to_disk_ts`, `xfs_inode_decode_bigtime`.
- Inode serialization: `xfs_inode_from_disk`, `xfs_inode_to_disk`, `xfs_inode_to_disk_iext_counters`.
- Verifiers: `xfs_dinode_verify`, `xfs_dinode_verify_fork`, `xfs_dinode_verify_forkoff`, `xfs_dinode_verify_nrext64`, `xfs_dinode_verify_metadir`.
- Hint validation: `xfs_inode_validate_extsize`, `xfs_inode_validate_cowextsize`.

Dependencies:
- Deeply tied to ondisk `struct xfs_dinode`, feature bits on `xfs_mount`, fork format helpers, metadir/reflink/bigtime support, and inode-fork formatting routines.
- Uses VFS inode helpers for uid/gid/timestamps/iversion.

Integration role:
- Main translation boundary between persistent inode format and runtime state.
- Buffer verifier path protects log recovery, read I/O, and writeback from consuming or emitting malformed inode clusters.

Risks:
- Version-conditional fields are dense: v1/v2/v3 inode layouts, large extent counters, bigtime, metadir, and zoned/rtrmap handling all branch here.
- Validation intentionally preserves some historical quirks for compatibility; callers must not “simplify” rules without understanding old-disk-format behavior.
- `xfs_inode_from_disk` may partially initialize forks; error path must destroy data fork if attr fork load fails.

Study notes:
- This file is both ABI policy and corruption defense.
- The hint validators document important historical exceptions, especially around realtime extent alignment propagation.
