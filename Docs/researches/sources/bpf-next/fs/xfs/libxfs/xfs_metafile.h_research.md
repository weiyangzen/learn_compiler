# Research: sources/bpf-next/fs/xfs/libxfs/xfs_metafile.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_metafile.h`
Purpose: declarations for metadata-inode flag policy and metadata-file block reservations.

Important symbols/configuration:
- Mandatory flag sets: `XFS_METAFILE_DIFLAGS`, `XFS_METADIR_DIFLAGS`.
- Prototypes for flag set/clear and reservation init/free/alloc helpers.
- External hooks `xfs_trans_metafile_iget` / `xfs_metafile_iget` are platform-specific inode loaders.

Dependencies:
- Used by metadir, quota, and metadata-btree code.

Integration role:
- Shared policy definition for “metadata inode” identity and reserved-space management.

Risks:
- External loader functions must enforce typed-metafile expectations consistently; this header only declares them.

Study notes:
- The flag macros are important because verifier code in `xfs_inode_buf.c` checks metadata inode requirements against them.
