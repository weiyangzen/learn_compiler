# Research: sources/bpf-next/fs/xfs/libxfs/xfs_zones.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_zones.c`
Purpose: validates block-layer zone descriptors against XFS zoned realtime geometry and converts zone state into an RT-group write pointer.

Important symbols/configuration:
- `xfs_validate_blk_zone_seq` validates sequential zones and derives `write_pointer` in fs blocks from zone `wp`.
- `xfs_validate_blk_zone_conv` only accepts `BLK_ZONE_COND_NOT_WP` for conventional zones.
- `xfs_validate_blk_zone` checks zone capacity and length against expected RT-group geometry, then dispatches by zone type.

Dependencies/integration:
- Depends on RT-group sizing exported by the superblock/mount (`expected_size`, `expected_capacity` supplied by caller).
- Error reporting uses `xfs_warn`; this is a validation front-end, not a repair path.

Risks:
- Requires all zones, including the last, to match the same capacity; this is a strong geometry assumption.
- Unsupported zone conditions/types are hard failures, so block-layer behavior changes would require explicit code updates.

Study notes:
- The returned `write_pointer` is expressed as `xfs_rgblock_t`, matching per-RT-group block accounting.
- This file validates device reality against XFS’s simplified zoned model rather than tolerating heterogeneous zones.
