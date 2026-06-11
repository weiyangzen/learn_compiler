# Research: sources/bpf-next/fs/xfs/libxfs/xfs_btree_staging.h

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_btree_staging.h`
- Purpose: API surface and data structures for staged/fake-root btrees and bulk-load configuration.
- Important symbols:
  - Fake roots: `struct xbtree_afakeroot`, `struct xbtree_ifakeroot`.
  - Stage/commit APIs: `xfs_btree_stage_afakeroot`, `xfs_btree_commit_afakeroot`, `xfs_btree_stage_ifakeroot`, `xfs_btree_commit_ifakeroot`.
  - Bulk-load callbacks: `xfs_btree_bload_get_records_fn`, `xfs_btree_bload_claim_block_fn`, `xfs_btree_bload_iroot_size_fn`.
  - Bulk-load config/state: `struct xfs_btree_bload`.
- Dependencies/configuration:
  - The header assumes callers know the target btree format well enough to supply sorted records, preallocated blocks, and correct inode-root sizing.
  - `if_fork` ownership/lifetime is external; the header only documents expectations.
- Integration role:
  - Defines the caller-facing protocol for constructing a new btree without exposing it through normal metadata until commit time.
  - Shared contract between bulk-loader clients and `xfs_btree_staging.c`.
- Risks:
  - `leaf_slack`/`node_slack` accept `-1` as a sentinel, so callers must not treat them as unsigned semantics.
  - `nr_blocks` excludes the inode-root block for inode-rooted trees, which is easy to misread.
- Study notes:
  - The comments are important here; they define lifecycle rules that the implementation enforces only partially with assertions.
