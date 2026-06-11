# Research: sources/bpf-next/fs/btrfs/raid-stripe-tree.c

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/raid-stripe-tree.c`
- Purpose: implementation of the RAID stripe tree, a mapping from logical extents to per-stripe physical locations for supported RAID/DUP data profiles.
- Important symbols: `btrfs_insert_one_raid_extent()` materializes one `btrfs_stripe_extent` item from a `btrfs_io_context`; `btrfs_insert_raid_extent()` drains an ordered extent’s `bioc_list`; `btrfs_get_raid_extent_offset()` resolves a logical address and stripe/devid to a physical offset; `btrfs_delete_raid_extent()` removes or trims stripe-extent items when logical ranges disappear; `btrfs_partially_delete_raid_extent()` rewrites shortened items.
- Dependencies/config: gated by `btrfs_fs_incompat(fs_info, RAID_STRIPE_TREE)` and presence of `fs_info->stripe_root`; consults `btrfs_need_stripe_tree_update()` via chunk-map lookup to skip unsupported profiles; uses Btrfs item search/insert/delete helpers and on-disk accessors for `btrfs_stripe_extent`/`btrfs_raid_stride`.
- Integration role: keeps stripe metadata synchronized with allocation and deletion paths, and provides lookup support for IO/bio splitting when a logical range spans non-contiguous physical mappings. `print-tree.c` also knows how to print `BTRFS_RAID_STRIPE_KEY` items.
- Risks: deletion logic is case-heavy and mutates items by delete-and-reinsert; correctness depends on careful handling of leaf splits (`btrfs_duplicate_item()` refresh) and partial overlap math (`frontpad`, left/right truncation, hole punching). Lookup returns `-ENODATA` for missing devid/profile matches and shortens `*length` when a contiguous bio must be split.
- Study notes: item key layout is `objectid = logical start`, `offset = logical length`; payload is a variable-length array of `btrfs_raid_stride`, one per stripe. The code assumes logically contiguous extents may still require IO splitting if physical layout changes across adjacent items.
