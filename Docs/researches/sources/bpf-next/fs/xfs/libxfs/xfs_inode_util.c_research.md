# Research: sources/bpf-next/fs/xfs/libxfs/xfs_inode_util.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_inode_util.c`
Purpose: misc inode utility logic for flag translation, inheritance, inode initialization/uninitialization, and in-core unlinked-list management.

Important symbols/configuration:
- Flag mapping: `xfs_flags2diflags`, `xfs_flags2diflags2`, `xfs_ip2xflags`.
- Project inheritance: `xfs_get_initial_prid`.
- Parent-to-child inheritance helpers: `xfs_inode_inherit_flags`, `xfs_inode_inherit_flags2`.
- Creation policy: `xfs_icreate_want_attrfork`, `xfs_inode_init`.
- AGI unlinked-list support: `xfs_iunlink`, `xfs_iunlink_remove`, helpers `xfs_iunlink_update_bucket`, `xfs_iunlink_insert_inode`, `xfs_iunlink_remove_inode`, `xfs_iunlink_update_backref`.
- Link count transitions: `xfs_droplink`, `xfs_bumplink`.
- Final inode teardown: `xfs_inode_uninit`.

Dependencies:
- Uses transaction, AGI/perag, inode-cache lookup, unlinked-list logging helpers, quota/inherit globals, attr-fork initialization, and verifier/hardening helpers.

Integration role:
- Controls inode birth/death state transitions and on-disk unlinked-list bookkeeping.
- Connects user-visible FS_XFLAG state to internal dinode flags and inheritance semantics.

Risks:
- Unlinked-list maintenance mixes ondisk singly-linked state with in-core backrefs; cache misses trigger reload helpers, and inconsistency is treated as corruption.
- Inheritance intentionally sanitizes broken historical extsize/cowextsize propagation rather than propagating verifier-breaking hints.
- `xfs_inode_uninit` assumes attr fork data already freed by attr inactive path.

Study notes:
- The unlinked-list commentary is important background for why XFS keeps in-core prev pointers only.
- `xfs_inode_init` is the main policy point for default attr-fork creation when parent pointers are enabled.
