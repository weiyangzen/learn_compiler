# Research: sources/bpf-next/fs/btrfs/inode-item.h

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/inode-item.h`
- Purpose: declarations and small helpers for inode-item/ref operations plus the truncate-control contract.
- Important symbols/config: `BTRFS_NEED_TRUNCATE_BLOCK`; `struct btrfs_truncate_control` fields (`inode`, `new_size`, `extents_found`, `last_size`, `sub_bytes`, `ino`, `min_type`, `skip_ref_updates`, `clear_extent_range`); flag packing helpers `btrfs_inode_combine_flags` / `btrfs_inode_split_flags`; `btrfs_extref_hash`.
- Dependencies/integration: exposes the API used by `free-space-cache.c` for truncating free-space cache inodes and by metadata code for inode ref insertion/removal/lookup.
- Risks/study notes: the header documents subtle truncate semantics: `min_type` filters which item types are removed, `new_size == 0` is paired with broad truncation, and `clear_extent_range` requires a real inode. `btrfs_extref_hash()` is part of the on-disk lookup key derivation for extended inode refs.
