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

## `sources/bpf-next/fs/btrfs/bio.c`
Purpose: Btrfs high-level bio submission/completion path. It maps logical I/O to devices/stripes, handles splitting, checksums, async submission, mirrored/parity writes, data-read verification, read repair, repair writes, zone-append handling, and bioset lifecycle.

Important symbols and flow:
- `btrfs_bio_init()` / `btrfs_bio_alloc()` initialize the Btrfs wrapper around `struct bio`.
- `btrfs_submit_bbio()` loops over `btrfs_submit_chunk()` until the whole logical bio is mapped/submitted. Chunking occurs when mapping length or zone-append constraints are smaller than bio length.
- `btrfs_split_bio()` creates clone bios for chunking, preserving ordered-extent state and status aggregation via `pending_ios`.
- `btrfs_bio_end_io()` collapses split-bio completion into the original bio and preserves first error status.
- Read path:
  - `btrfs_submit_chunk()` preloads checksums with `btrfs_lookup_bio_sums()`.
  - `simple_end_io_work()` / `btrfs_raid56_end_io()` call `btrfs_check_read_bio()` for data reads.
  - `btrfs_check_read_bio()` validates checksums sector-by-sector and triggers repair reads.
- Repair path:
  - `repair_one_sector()` allocates repair bios against alternate mirrors.
  - `btrfs_end_repair_bio()` retries mirrors until checksum-valid data is found, then rewrites bad copies via `btrfs_repair_io_failure()`.
  - `struct btrfs_failed_bio` tracks outstanding repair attempts.
- Write path:
  - `btrfs_bio_csum()` computes metadata/data checksums.
  - `should_async_write()` and `btrfs_wq_submit_bio()` offload expensive checksum+submit work to worker threads when appropriate.
  - `btrfs_submit_bio()` handles single-device I/O, RAID56 parity operations, or mirrored writes via clones.
- Device submission:
  - `btrfs_submit_dev_bio()` validates device state, handles zone-append opcode rewriting, updates read stats, and submits via direct submit or blkcg punt.
- Init/teardown:
  - `btrfs_bioset_init()` / `btrfs_bioset_exit()` manage biosets and the failed-bio mempool.

Dependencies and integration:
- Depends on block layer `bio` APIs, biosets/mempools/workqueues, and Btrfs mapping/raid/zoned/checksum helpers such as `btrfs_map_block`, `raid56_parity_*`, `btrfs_lookup_bio_sums`, `btree_csum_one_bio`, `btrfs_csum_one_bio`, `btrfs_use_zone_append`.
- Integrates with ordered extents, filesystem device stats, scrub/dev-replace, RAID stripe tree search, and cgroup-aware submission.

Risks and tricky behavior:
- Split-bio completion is subtle: clone bios use `private` to point at the original bio, and `pending_ios` plus atomic first-error capture must remain balanced.
- Read repair assumes inode-backed data I/O; metadata integrity is delegated to callers.
- Zone append rewrites sector/opcode at submission time, so `orig_physical` / `orig_logical` handling is critical for checksums and ordered extents.
- Async checksum mode changes execution context and completion ordering; `async_csum` waits in `btrfs_bio_end_io()`.
- Repair reads iterate mirrors and may perform writeback to all other mirrors once one good copy is found; that logic is correctness-sensitive for RAID redundancy.
- The code differentiates Btrfs op classes (`BTRFS_MAP_WRITE`) from raw block ops (`REQ_OP_*`); changes must preserve both layers’ semantics.

Study notes:
- Follow the lifecycle of one `btrfs_bio`: alloc/init -> `btrfs_submit_chunk()` -> mapping/split/csum -> lower-level submit -> workqueue endio -> checksum/repair -> `btrfs_bio_end_io()`.
- Keep three paths distinct: single-mirror fast path, mirrored write cloning, and RAID56 parity path.
- The `saved_iter` fields are central for read verification/repair because endio walks the original block boundaries, not just current iterator state.

## `sources/bpf-next/fs/btrfs/bio.h`
Purpose: declares the Btrfs bio wrapper and the public submission/repair APIs used by the filesystem’s I/O path.

Important symbols/configuration:
- `struct btrfs_bio` is the high-level I/O container. It embeds:
  - common identity/state: `inode`, `file_offset`, `end_io`, `private`, `pending_ios`, `mirror_num`, `status`, flags.
  - read-specific state: `csum`, inline checksum buffer, `saved_iter`.
  - write-specific state: ordered extent pointer, ordered sums, async checksum work/completion, `orig_physical`, `orig_logical`.
  - metadata-read state: `struct btrfs_tree_parent_check`.
  - embedded `struct bio` last, matching bioset allocation expectations.
- `BTRFS_BIO_INLINE_CSUM_SIZE` defines the small inline checksum buffer before heap fallback.
- `REQ_BTRFS_CGROUP_PUNT` is the private op flag used to submit from the owning blkcg context.
- Inline helper `btrfs_bio()` converts `struct bio *` to `struct btrfs_bio *`.
- `btrfs_backref_has_tree_block_info()` is a tiny helper for non-skinny metadata inline backref iteration.

Dependencies and integration:
- Includes block-layer bio/workqueue types and `tree-checker.h` for metadata parent validation state.
- Acts as the ABI between higher Btrfs code building bios and `bio.c` implementing submission/completion.

Risks and study notes:
- The unionized layout means callers must respect which fields are valid for data reads, data writes, or metadata reads; accidental cross-use would be hard to diagnose.
- `inode` is effectively mandatory for most paths; the implementation only tolerates `NULL` in narrowly defined cases.
- The comment that `bio` must be last is an allocation/layout invariant, not just style.
- For code reading, pair this file with `bio.c`; most fields only make sense when traced through the submission and endio paths.
