# Research: sources/bpf-next/fs/btrfs/tree-checker.c

Source group: `group-003546-704a522cb676`
Grouped report: `Docs/researches/groups/group-003546-704a522cb676_research.md`

## `sources/bpf-next/fs/btrfs/tree-checker.c`

- Purpose: comprehensive on-read validation for Btrfs tree blocks. It attempts to catch corruption or fuzzed images early by validating leaf/node structure, key ordering, item boundaries, and many item-type-specific invariants before the rest of the filesystem trusts the contents.
- Important symbols/configuration: generic reporters (`generic_err`, `file_extent_err`, `dir_item_err`, `block_group_err`, `chunk_err`, `dev_item_err`, `extent_err`) standardize diagnostics; `check_*` helpers validate many item families (`EXTENT_DATA`, csum, dir/xattr, inode refs/extrefs, block groups, chunks, dev items/extents, inode/root items, extent/backref items, RAID stripe items, free-space items, remap keys); `__btrfs_check_leaf()` and `__btrfs_check_node()` perform structural scans and dispatch to item validators; `btrfs_check_chunk_valid()`, `btrfs_check_eb_owner()`, and `btrfs_verify_level_key()` provide reusable validation hooks beyond leaf/node scanning.
- Dependencies/integration: heavily uses Btrfs accessors and format definitions from many local headers; gates checks on incompat flags like `SKINNY_METADATA`, `RAID_STRIPE_TREE`, `REMAP_TREE`, `EXTENT_TREE_V2`, and mixed-groups mode; exported entry points are also meant for userspace tooling (`btrfs-progs`) per the header comment.
- Risks/study notes: this file is format-critical and conservative by design, so false positives are as dangerous as missed corruption; many checks intentionally avoid relying on external state beyond what is safe at read time; there are debug-only assertions/warnings for invariants that are not enforced on production mounts; the most valuable study path is to map each `check_*` helper to its on-disk item layout and the exact corruption class it prevents.
