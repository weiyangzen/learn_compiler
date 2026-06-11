# Research: sources/bpf-next/fs/btrfs/delalloc-space.c

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/delalloc-space.c`
- Purpose: implements Btrfs delalloc reservation/accounting for data and metadata. The file-level comment is the key model: data flows through `bytes_may_use -> bytes_reserved -> bytes_used`, while metadata is tracked per-inode through `outstanding_extents`, `csum_bytes`, and `inode->block_rsv`.
- Important symbols: `btrfs_check_data_free_space()`, `btrfs_free_reserved_data_space*()`, `btrfs_delalloc_reserve_metadata()`, `btrfs_delalloc_release_metadata()`, `btrfs_delalloc_release_extents()`, `btrfs_delalloc_shrink_extents()`, `btrfs_delalloc_reserve_space()`. `data_sinfo_for_inode()` special-cases zoned data relocation roots; `calc_inode_reservations()` and `btrfs_calculate_inode_block_rsv_size()` are the metadata sizing core.
- Dependencies/integration/risks: depends on `space-info`, `block-rsv`, qgroup APIs, inode flags, and extent sizing helpers. Call order matters: metadata reservation updates inode counters before adding bytes to `block_rsv` to avoid races with ordered completion. Main risks are mismatched aligned lengths, wrong `qgroup_free` choice on release, and failing to pair reserve/release/extents transitions, which would skew ENOSPC/qgroup accounting.
