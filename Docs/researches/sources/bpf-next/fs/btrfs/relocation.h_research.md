# Research: sources/bpf-next/fs/btrfs/relocation.h

Source group: `group-003541-cf91474563f9`
Grouped report: `Docs/researches/groups/group-003541-cf91474563f9_research.md`

## `sources/bpf-next/fs/btrfs/relocation.h`
- Purpose: public interface for relocation/remap support. It declares block-group relocation, reloc-root maintenance, recovery, checksum cloning, relocation-aware COW hooks, snapshot hooks, cancellation checks, reloc-root lookup, remap translation/removal, and final stripe-removal notification.
- Important configuration: `should_relocate_using_remap_tree()` gates the remap-tree algorithm. It requires the `REMAP_TREE` incompat feature and rejects system block groups plus `BTRFS_BLOCK_GROUP_METADATA_REMAP`, so callers can branch between remap-based and classic relocation.
- Dependencies/integration: depends on core Btrfs types such as `btrfs_fs_info`, `btrfs_root`, `btrfs_trans_handle`, `btrfs_ordered_extent`, `btrfs_pending_snapshot`, `btrfs_chunk_map`, and `btrfs_block_group`. The header is the boundary that lets transaction, ordered-extent, snapshot, and block-group code call into relocation logic.
- Risks: policy is encoded in a small inline helper, so flag semantics matter. If block-group feature bits or incompat-feature behavior change elsewhere, this header-level gate can silently redirect the whole relocation path.
- Study notes: use this file as the index of the relocation subsystem. Group functions into classic relocation, remap-tree helpers, snapshot integration, and recovery/cancellation to navigate the much larger `relocation.c`.
