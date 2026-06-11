# Research: sources/bpf-next/fs/xfs/xfs_iops.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iops.h`
- Purpose: declarations for inode-operation support shared across XFS.
- Important symbols: `xfs_vn_setattr_size`, `xfs_inode_init_security`, `xfs_setup_inode`, `xfs_setup_iops`, `xfs_diflags_to_iflags`, and atomic-write stat helper prototypes.
- Integration/dependencies: included by code that needs VFS inode setup or stat-reporting helpers.
- Risks: small surface, but changes here ripple into inode initialization and statx behavior.
- Study notes: this header exposes the boundary between VFS-facing inode logic and lower XFS internals.
