# Research: sources/bpf-next/fs/btrfs/backref.h

Source group: `group-003529-4bbd24fc49cd`
Grouped report: `Docs/researches/groups/group-003529-4bbd24fc49cd_research.md`

## `sources/bpf-next/fs/btrfs/backref.h`
Purpose: public/internal interface for Btrfs backref walking, sharedness checks, inode/path enumeration, tree-block backref iteration, and the metadata backref cache graph.

Important symbols/configuration:
- `BTRFS_ITERATE_EXTENT_INODES_STOP` is a non-error early-stop sentinel distinct from internal walk return values.
- `iterate_extent_inodes_t` callback shape: `(inum, offset, num_bytes, root, ctx)`.
- `struct btrfs_backref_walk_ctx` is the main caller-supplied control block. Key knobs are `bytenr`, `extent_item_pos`, `ignore_extent_item_pos`, `skip_inode_ref_list`, `trans`, `time_seq`, `refs`, `roots`, optional cache callbacks, and optional filters/hooks (`indirect_ref_iterator`, `check_extent_item`, `skip_data_ref`).
- `struct btrfs_backref_share_check_ctx` holds reusable state/caches for repeated `btrfs_is_data_extent_shared()` calls: current/previous leaf, per-level path cache, and a small recent-extent result cache.
- `struct prelim_ref` is the normalized interim backref record used by the resolver.
- `struct btrfs_backref_iter` is a commit-root-only iterator over tree block refs.
- `struct btrfs_backref_node`, `struct btrfs_backref_edge`, `struct btrfs_backref_cache` define the in-memory graph cache for tree-block ancestry.

Dependencies and integration:
- Pulls in Btrfs core types from `ctree.h`, `extent_io.h`, `disk-io.h`, `locking.h`, and UAPI tree definitions.
- Exposes APIs consumed by backref users such as fiemap/sharedness checks, path reconstruction, relocation, and other extent-tree clients.

Risks and study notes:
- `btrfs_backref_walk_ctx` has several mutually dependent fields; misuse of `trans` vs `time_seq` vs commit-root mode can silently change consistency guarantees.
- Cache callbacks in `btrfs_backref_walk_ctx` are only meaningful for certain walkers; `indirect_ref_iterator` specifically expects cache support.
- `btrfs_backref_iter` currently only supports tree-block iteration in commit-root mode; callers should not generalize it to data extents.
- The header comments are valuable: they encode non-obvious invariants, especially for sharedness caching and inode list suppression.
