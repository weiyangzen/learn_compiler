# Research: sources/bpf-next/fs/xfs/libxfs/xfs_inode_buf.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_inode_buf.h`
Purpose: public declarations for inode buffer mapping, inode serialization/verification, and bigtime helpers.

Important symbols/configuration:
- `struct xfs_imap`: on-disk inode chunk locator (`im_blkno`, `im_len`, `im_boffset`).
- Prototypes for `xfs_imap_to_bp`, `xfs_inode_to_disk`, `xfs_inode_from_disk`, `xfs_dinode_verify`, hint validators.
- `xfs_inode_encode_bigtime`: converts `timespec64` to bigtime scalar.
- `xfs_dinode_good_version`: allowed versions depend on `xfs_has_v3inodes(mp)`.

Dependencies:
- Requires `xfs_mount`, `xfs_trans`, `xfs_buf`, `xfs_dinode`, timestamp types.

Integration role:
- Shared interface used by inode read/write paths and verifier callers.
- Encodes feature gating rules used across buffer verification.

Risks:
- Header-level inline version check means callers inherit current feature-policy assumptions directly.
- Prototype surface mixes serialization and validation; misuse can skip verifier logic.

Study notes:
- Useful as the narrow contract for dinode <-> inode transitions; implementation detail lives in `xfs_inode_buf.c`.
