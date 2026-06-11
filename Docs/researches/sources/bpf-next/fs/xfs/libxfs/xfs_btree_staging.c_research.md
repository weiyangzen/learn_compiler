# Research: sources/bpf-next/fs/xfs/libxfs/xfs_btree_staging.c

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_btree_staging.c`
- Purpose: support for staging cursors and fake roots used to bulk-load an entirely new btree off to the side, then atomically attach it later.
- Important symbols:
  - Fake-root state transitions: `xfs_btree_stage_afakeroot`, `xfs_btree_commit_afakeroot`, `xfs_btree_stage_ifakeroot`, `xfs_btree_commit_ifakeroot`.
  - Bulk-load internals: `xfs_btree_bload_drop_buf`, `xfs_btree_bload_prep_block`, `xfs_btree_bload_leaf`, `xfs_btree_bload_node`.
  - Geometry planning: `xfs_btree_bload_max_npb`, `xfs_btree_bload_desired_npb`, `xfs_btree_bload_level_geometry`, `xfs_btree_bload_ensure_slack`, `xfs_btree_bload_compute_geometry`.
  - Execution: `xfs_btree_bload`.
- Dependencies/configuration:
  - Requires a staging cursor (`XFS_BTREE_STAGING`) and relies on caller-supplied callbacks in `struct xfs_btree_bload` for record production, block claiming, and inode-root sizing.
  - Uses delayed-write buffer lists instead of transactional mutation while constructing the new tree.
- Integration role:
  - This is the bulk-loader for rebuild/repair workflows.
  - It bridges generic btree formatting code with caller-managed preallocation and final root handoff.
- Risks:
  - Normal btree operations are explicitly unsupported on staging cursors; using them would violate invariants assumed elsewhere.
  - Geometry computation is subtle for inode-rooted trees because inode-root capacity differs from regular blocks and can permit record roots depending on `XFS_BTGEO_IROOT_RECORDS`.
  - Slack handling changes fill ratios and therefore height/block-count calculations; bad callback sizing would cascade into under/overallocation.
  - Bulk loading assumes all blocks are preallocated to avoid mid-build `ENOSPC`.
- Study notes:
  - Understand this as a builder pipeline: compute geometry, claim blocks, fill leaves, fill internal nodes, then publish the fake root.
  - The left-sibling/right-sibling wiring happens incrementally in `xfs_btree_bload_prep_block`.
