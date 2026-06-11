# Research: sources/bpf-next/fs/btrfs/raid-stripe-tree.h

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/raid-stripe-tree.h`
- Purpose: public declarations and small inline helpers for RAID stripe tree support.
- Important symbols: `BTRFS_RST_SUPP_BLOCK_GROUP_MASK` defines supported data profiles; exported APIs are `btrfs_delete_raid_extent()`, `btrfs_get_raid_extent_offset()`, and `btrfs_insert_raid_extent()`, plus test-only `btrfs_insert_one_raid_extent()`.
- Inline helpers: `btrfs_need_stripe_tree_update()` gates stripe-tree maintenance to data block groups with supported profiles and the `RAID_STRIPE_TREE` incompat bit set; `btrfs_num_raid_stripes()` derives payload arity from item size.
- Dependencies/config: includes `uapi/linux/btrfs_tree.h`, `fs.h`, and `accessors.h`; behavior is tightly tied to on-disk stripe-item encoding.
- Integration role: shared utility layer for allocation, ordered-extent completion, and physical-offset lookup code paths.
- Risks/study notes: `btrfs_num_raid_stripes()` is pure size division, so callers must ensure item sizes are valid multiples of `struct btrfs_raid_stride`.
