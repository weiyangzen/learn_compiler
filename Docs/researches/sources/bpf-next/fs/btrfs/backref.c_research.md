# Research: sources/bpf-next/fs/btrfs/backref.c

Source group: `group-003529-4bbd24fc49cd`
Grouped report: `Docs/researches/groups/group-003529-4bbd24fc49cd_research.md`

## `sources/bpf-next/fs/btrfs/backref.c`
Purpose: core Btrfs backreference walker and resolver. It maps an extent/data block to parent tree blocks, roots, leaves, inodes, and paths; also provides fast “is this data extent shared?” checks and a metadata backref cache builder used by relocation / tree-walking code.

Important symbols and flow:
- `struct extent_inode_elem` carries `(inum, offset, num_bytes)` chains attached to leaves/refs.
- `find_parent_nodes()` is the central routine. It gathers delayed refs, inline refs, keyed refs, resolves indirect refs into direct parents, and fills `ctx->refs` / `ctx->roots`.
- `add_inline_refs()`, `add_keyed_refs()`, `add_delayed_refs()` normalize different on-disk and in-memory backref forms into `struct prelim_ref`.
- `prelim_ref_*` helpers (`prelim_ref_compare`, `prelim_ref_insert`, `prelim_release`) use RB trees to merge duplicate refs and track refcount deltas, including negative delayed-drop refs.
- `resolve_indirect_ref()` / `resolve_indirect_refs()` search owning trees to turn `(root,key,level)` into concrete parent bytenrs/leaves.
- `btrfs_is_data_extent_shared()` is a short-circuit sharedness probe for data extents. It uses `struct share_check`, path-level cache entries, and a small recent-extents cache to avoid repeated expensive walks.
- `iterate_extent_inodes()`, `iterate_inodes_from_logical()`, `paths_from_inode()`, `btrfs_ref_to_path()` are higher-level query helpers built on the backref walk.
- `btrfs_backref_iter_*` exposes a lightweight iterator over tree-block backrefs in commit-root mode.
- `btrfs_backref_*cache*` functions build/maintain a graph of metadata blocks and parent edges for relocation/general cache users.

Dependencies and integration:
- Heavy dependence on Btrfs tree search/navigation APIs: `btrfs_search_slot`, `btrfs_next_item/leaf`, old-root variants, extent-tree readers, delayed-ref structures, `ulist`, RB trees, tree-mod-log sequencing, and root lookup helpers.
- Uses commit-root semaphore / active transaction / tree-mod-log sequence to select a consistent view.
- Tied to extent item layout details (`BTRFS_EXTENT_ITEM_KEY`, `BTRFS_METADATA_ITEM_KEY`, inline ref encoding, skinny metadata, shared vs indirect refs).
- Integrated with fiemap/sharedness queries, qgroups/commit-root walks, relocation backref cache construction, and inode/path reporting.

Risks and tricky behavior:
- Sharedness logic intentionally short-circuits; correctness depends on subtle handling of delayed drop refs (`have_delayed_delete_refs`) and cache invalidation against snapshot/drop generations.
- Indirect data ref search works around historical offset underflow by zeroing oversized offsets; correct but potentially very expensive.
- Many ownership transfers of `inode_list` chains between temp refs, `ulist` nodes, and callers. Error paths are careful, but this is high-risk code for leaks/double-frees/use-after-free if modified.
- Mixed direct/indirect refs and multi-leaf data extents disable the path cache because the cache assumes one path.
- Some cases return sentinel values (`BACKREF_FOUND_SHARED`, `BACKREF_FOUND_NOT_SHARED`, `BTRFS_ITERATE_EXTENT_INODES_STOP`) rather than plain errno; callers must preserve semantics.
- Backref cache graph code assumes strict invariants (`checked`, `detached`, upper/lower link consistency) and panics on duplicate RB insertion.

Study notes:
- Read `find_parent_nodes()` first, then the three ref collectors and `resolve_indirect_refs()`.
- Separate two domains mentally: data-extents-to-file-items/inodes vs metadata-blocks-to-parent-blocks/roots.
- The code treats “direct sharing” (multiple reference items/counts) differently from “path sharing” through shared subtrees after snapshotting.
- `prelim_ref` trees are the normalization layer; understanding their merge key explains most of the algorithm.
