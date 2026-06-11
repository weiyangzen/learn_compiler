## `sources/bpf-next/fs/xfs/scrub/agheader.c`

Purpose: Scrubs XFS allocation-group headers and secondary superblocks, validating on-disk AG metadata against mount-time geometry, per-AG cached state, and related btrees/rmap state.

Important symbols/configuration:
- `xchk_setup_agheader` enables drain gates when intent draining is needed, then reuses filesystem scrub setup.
- `xchk_superblock` validates secondary superblocks only (`agno == 0` skipped), comparing many fields against `mp->m_sb` and distinguishing corruption vs preen-worthy drift.
- `xchk_superblock_ondisk_size` derives the valid serialized superblock length from feature flags such as `zoned`, `metadir`, `metauuid`, `crc`, `logv2`, `sector`.
- `xchk_agf`, `xchk_agfl`, `xchk_agi` validate AGF/AGFL/AGI structure, counters, roots, levels, and in-core `perag` mirrors.
- Xref helpers like `xchk_agf_xref_*`, `xchk_agi_xref_*`, `xchk_superblock_xref`, `xchk_agfl_block_xref` compare headers against freespace, inode, rmap, refcount state.

Dependencies/integration:
- Relies heavily on scrub framework state in `struct xfs_scrub` and per-AG state in `sc->sa`.
- Uses low-level XFS readers/verifiers such as `xfs_sb_read_secondary`, `xchk_ag_read_headers`, `xfs_alloc_read_agfl`, `xfs_perag_get`, `xfs_verify_agbno`, `xfs_verify_agino_or_null`.
- Integrates with btree cursors initialized through `xchk_ag_btcur_init` and cross-reference helpers from other scrub modules.

Risks:
- Feature-dependent field validation is subtle; `metadir`, `crc`, `reflink`, `rmapbt`, `finobt`, `lazysbcount` change which fields are required, zeroed, or only preen-checked.
- AGFL validation treats duplicates and invalid agbnos as corruption; ordering and count logic depend on `agf_flfirst/fllast/flcount`.
- `xchk_iunlink` trusts AGI locking to make unlinked-list traversal stable; any mismatch between cached inode state and AGI is treated as corruption.

Study notes:
- Good entry points are `xchk_superblock`, `xchk_agf`, `xchk_agfl`, `xchk_agi`.
- The main pattern is: read header, do structural checks, compare with in-core counters, then cross-reference via other metadata indexes.
- Pay attention to where code calls `xchk_block_set_corrupt` vs `xchk_block_set_preen`; that distinction encodes repair policy.

## `sources/bpf-next/fs/xfs/scrub/agheader_repair.c`

Purpose: Repairs damaged AG headers and secondary superblocks by reconstructing header state from surviving btrees, rmap data, AGFL contents, and in-core unlinked inode state.

Important symbols/configuration:
- `xrep_superblock` rewrites secondary supers from primary `mp->m_sb`, clearing `NEEDSREPAIR` and log incompat flags on CRC filesystems.
- `xrep_agf` rebuilds AGF roots/counters; it requires `rmapbt` and uses `xrep_find_ag_btree_roots`.
- `xrep_agfl` reconstructs AGFL membership from `OWN_AG` rmap records minus active metadata blocks and minus crosslinked extents.
- `xrep_agi` rebuilds AGI roots/counters and reconstructs unlinked inode buckets.
- Helper structs: `xrep_agf_allocbt`, `xrep_agfl`, `xrep_agfl_fill`, `xrep_agi` carry staged reconstruction state.

Dependencies/integration:
- Depends on repair infrastructure: `xrep_roll_ag_trans`, `xrep_reap_agblocks`, `xfarray`, `xagb_bitmap`, `xagino_bitmap`, `xrep_find_ag_btree`.
- Uses transactional logging (`xfs_trans_buf_set_type`, `xfs_trans_log_buf`, `xfs_alloc_log_agf`) and explicitly reinitializes `perag` flags/counters after commit.
- AGI repair integrates with live inode cache via `xfs_iunlink_lookup`, `xchk_iget`, `xfs_iunlink_log_inode`, radix tree scans of `pag_ici_root`.

Risks:
- Several “chicken and egg” paths rely on partially trusted AGF/AGFL/rmap state just long enough to recover roots; failures return `-EFSCORRUPTED`.
- AGI unlinked-list repair is concurrency-sensitive and intricate: it stages forward/back links separately and may reload on-disk unlinked inodes into cache.
- Error recovery reverts in-memory buffers and clears `XFS_AGSTATE_*_INIT`, so partial failure must leave per-AG state stale rather than trusted.

Study notes:
- `xrep_agf_find_btrees` and `xrep_agfl_collect_blocks` are the core reconstruction algorithms for freespace metadata.
- `xrep_iunlink_rebuild_buckets` is the core AGI repair flow; read it alongside `xrep_iunlink_commit`.
- This file shows the standard repair pattern: find surviving indexes, rewrite header, recompute counters from btrees, log buffer, refresh in-core state, roll transaction.

## `sources/bpf-next/fs/xfs/scrub/agino_bitmap.h`

Purpose: Thin type-safe wrapper around `xbitmap32` for per-AG inode numbers (`xfs_agino_t`).

Important symbols/configuration:
- `struct xagino_bitmap` contains one `struct xbitmap32`.
- Inline wrappers: `xagino_bitmap_init`, `destroy`, `clear`, `set`, `test`, `walk`.

Dependencies/integration:
- Depends entirely on `xbitmap32_*` APIs from `bitmap.[ch]`.
- Used by AGI repair code to track unlinked inode sets and unresolved bucket members.

Risks:
- No extra validation beyond type narrowing; misuse inherits `xbitmap32` semantics and limits.
- Since everything is inline, correctness depends on included `xbitmap32` behavior.

Study notes:
- This header exists to make AGI repair code clearer and reduce accidental mixing of inode-number and block-number bitmaps.

## `sources/bpf-next/fs/xfs/scrub/alloc.c`

Purpose: Scrubs AG free-space btrees (`bnobt` and `cntbt`) and provides a shared xref helper for checking that space is allocated, not free.

Important symbols/configuration:
- `xchk_setup_ag_allocbt` sets drain gates, initializes AG btree scrub state, and invokes repair setup if repair is possible.
- `xchk_allocbt_rec` validates each freespace record via `xfs_alloc_check_irec`, mergeability checks, and cross-references.
- `xchk_allocbt_xref_other` ensures each bnobt record has a matching cntbt record, and vice versa.
- `xchk_allocbt_mergeable` flags adjacent mergeable records as corruption, since freespace records should be coalesced.
- `xchk_xref_is_used_space` is a reusable helper that rejects metadata/data extents overlapping freespace records.

Dependencies/integration:
- Uses generic scrub btree walker `xchk_btree`.
- Consumes cursors from `sc->sa.bno_cur` and `sc->sa.cnt_cur`.
- Cross-references with inode chunks, ownership, shared extents, and CoW staging via helpers from other scrub modules.

Risks:
- Cross-reference logic depends on `sm_type`; wrong scrub type would compare against the wrong sibling tree.
- Mergeability check assumes adjacent extents under `uint32_t` length limits should already have been merged.
- `xchk_xref_is_used_space` silently skips if the bnobt cursor is absent or xrefs are disabled.

Study notes:
- This file is a compact example of scrub-record validation: decode on-disk record, validate local invariants, then xref against peers.
- `xchk_xref_is_used_space` is used elsewhere for AG header and mapping validation.

## `sources/bpf-next/fs/xfs/scrub/alloc_repair.c`

Purpose: Reconstructs free-space btrees from reverse mappings, stages new bnobt/cntbt trees, installs them, updates AGF accounting, and reaps old trees.

Important symbols/configuration:
- `struct xrep_abt` is the central repair state: old `OWN_AG` blocks, exclusions, staged new btrees, free-space record array, counts.
- `xrep_setup_ag_allocbt` flushes busy extents before repair.
- `xrep_abt_find_freespace` derives free extents from gaps in the rmapbt plus subtraction of rmapbt/AGFL/metadata-owned blocks.
- `xrep_abt_reserve_space` iteratively steals space from free records for new btree blocks based on computed bulk-load geometry.
- `xrep_abt_build_new_trees` sorts records, stages cntbt and bnobt, updates alternate per-AG btree heights, bulk-loads, commits staged roots, and resets AGF counters.
- `xrep_revalidate_allocbt` re-scrubs both trees after rebuild.

Dependencies/integration:
- Heavy use of `xfarray`, `xagb_bitmap`, `xrep_newbt`, `xrep_reap_agblocks`, and reverse-mapping queries.
- Requires `rmapbt`; uses `ino_cur`, `refc_cur`, AGFL reader, and AG header state in `sc->sa`.
- Updates in-core AGF state via `xrep_reinit_pagf` and uses deferred frees/rmaps.

Risks:
- The algorithm depends on correctly distinguishing former bnobt/cntbt blocks from all `OWN_AG` blocks, which also include rmapbt and AGFL.
- Reservation loop mutates the free-record array while repeatedly recomputing geometry; ordering/resort correctness matters.
- Alternate btree height fields (`pagf_repair_*`) are a compatibility hack to avoid verifier failures while old blocks are still in AIL.

Study notes:
- The large comment block at top is important; it explains the bitmap subtraction model and why repair tracks `OWN_AG` space this way.
- Follow the flow: collect free extents -> reserve new-tree space -> bulk load staged trees -> update counters -> reap old tree blocks.

## `sources/bpf-next/fs/xfs/scrub/attr.c`

Purpose: Scrubs inode extended-attribute metadata, including shortform and leaf/block formats, plus logical lookup of every attribute by name/hash.

Important symbols/configuration:
- `xchk_setup_xattr_buf` allocates/reallocates `xchk_xattr_buf` scratch space: used/free bitmaps, salvage name buffer, value buffer.
- `xchk_setup_xattr` optionally prepares repair state, preallocates maximum buffers under `XCHK_TRY_HARDER`, then locks inode contents.
- `xchk_xattr_actor` validates each attribute encountered by the xattr walk: flags, name validity, parent-pointer payload, successful lookup via `xfs_attr_get_ilocked`.
- `xchk_xattr_set_map` tracks byte ownership ranges inside shortform or leaf blocks.
- `xchk_xattr_block` and `xchk_xattr_rec` verify attr leaf structure, entry ordering, name/value placement, freemap consistency, and hashes.
- `xchk_xattr_check_sf` validates shortform packing and flags.

Dependencies/integration:
- Uses da-btree scrub framework (`xchk_da_btree`, `xchk_da_btree_hash`) and xattr walkers/listing helpers.
- Depends on `xfs_attr_*`, `xfs_parent_valuecheck`, and geometry from `mp->m_attr_geo`.
- Repair-related setup uses `xrep_setup_xattr`, but the visible file only scrubs.

Risks:
- Buffer sizing failures deliberately surface as `-EDEADLOCK` to trigger retry with maximal allocation; callers must understand that contract.
- `xchk_xattr_block` assumes `freemap` exists but allocation depends on `xchk_xattr_want_freemap`; setup paths must match usage.
- Parent-pointer attrs are special-cased and validated differently from ordinary attrs.

Study notes:
- This file mixes structural validation and semantic lookup validation.
- The two key invariants are internal leaf packing correctness and external retrievability through hash/name lookup.

## `sources/bpf-next/fs/xfs/scrub/attr.h`

Purpose: Declares temporary xattr scrub/repair buffer state and helper APIs.

Important symbols/configuration:
- `struct xchk_xattr_buf` holds `usedmap`, `freemap`, salvage `name` buffer, and reusable `value` buffer with tracked size.
- Exposes `xchk_xattr_set_map` and `xchk_setup_xattr_buf`.

Dependencies/integration:
- Shared by scrub and repair implementations in `attr.c` and `attr_repair.c`.

Risks:
- Lifetime/cleanup is external; callers must use `sc->buf_cleanup`.
- `freemap` is optional per setup logic, so consumers must be careful when assuming it exists.

Study notes:
- This header is mostly shared scratch-state plumbing for attr validation and salvage.

## `sources/bpf-next/fs/xfs/scrub/attr_repair.c`

Purpose: Salvages recoverable xattrs from a damaged attr fork into a temporary file, tracks live parent-pointer updates, then atomically swaps rebuilt attr contents back.

Important symbols/configuration:
- `struct xrep_xattr` is the central state: tempfile exchange state, staged key/value stores (`xfarray` + `xfblob`), parent-pointer replay state, live dir hook, scratch args.
- `xrep_setup_xattr` enables dirent fs gates when parent pointers are present and creates a tempfile.
- Salvage path: `xrep_xattr_recover_sf`, `xrep_xattr_recover_leaf`, `xrep_xattr_recover`, `xrep_xattr_salvage_attributes`.
- Staged replay path: `xrep_xattr_flush_stashed`, `xrep_xattr_insert_rec`.
- Parent-pointer concurrency path: `xrep_xattr_live_dirent_update`, `xrep_xattr_replay_pptr_updates`, `xrep_xattr_full_reset`.
- Commit path: `xrep_xattr_rebuild_tree`, `xrep_xattr_swap`, `xrep_xattr_reset_fork`, `xrep_xattr_reset_tempfile_fork`.

Dependencies/integration:
- Uses tempfile/exchange helpers (`xrep_tempfile_*`, `xrep_tempexch_*`) and requires `xfs_has_exchange_range`.
- Uses xattr and parent-pointer operations (`xfs_attr_set`, `xfs_parent_set`, `xfs_parent_unset`), plus dir update hooks.
- Depends on scrub scratch buffer from `attr.h`, blob/array staging helpers, and reap helpers to remove old attr blocks.

Risks:
- Live parent-pointer updates during long repairs can invalidate previously flushed tempfile state; code handles this via full reset and by disabling mid-repair flushing afterward.
- Buffer-cache salvage of remote xattr blocks is tricky; comments explicitly warn about aliased multiblock buffers and crosslinked attr forks.
- Repair drops and reacquires transactions/locks multiple times; the correctness model depends on holding IOLOCK to block xattr mutation while allowing necessary temp-file operations.

Study notes:
- This is one of the more complex repair implementations because it repairs content, not just indexes.
- Read in three phases: salvage damaged attrs, keep tempfile in sync with live parent-pointer churn, then exchange attr forks atomically.

## `sources/bpf-next/fs/xfs/scrub/attr_repair.h`

Purpose: Small interface header for attr-fork repair helpers shared with other scrub/repair code.

Important symbols/configuration:
- Declares `xrep_xattr_swap`, `xrep_xattr_reset_fork`, `xrep_xattr_reset_tempfile_fork`.

Dependencies/integration:
- Depends on `struct xrep_tempexch` and `struct xfs_scrub` from surrounding scrub/repair code.

Risks:
- None in-header; semantics are defined by the repair implementation.

Study notes:
- This header marks the attr repair operations that are reusable outside the main repair entrypoint.

## `sources/bpf-next/fs/xfs/scrub/bitmap.c`

Purpose: Implements sparse interval-based bitmaps for 64-bit and 32-bit coordinate spaces, backed by Linux interval trees over rbtrees.

Important symbols/configuration:
- `struct xbitmap64_node` / `xbitmap32_node` represent inclusive `[start,last]` set-bit runs.
- `INTERVAL_TREE_DEFINE` generates interval-tree primitives used for overlap/adjacency searches.
- Core operations: `*_init`, `*_destroy`, `*_set`, `*_clear`, `*_disunion`, `*_hweight`, `*_walk`, `*_empty`, `*_test`.
- `xbitmap32_count_set_regions` counts extent runs in 32-bit bitmaps.

Dependencies/integration:
- Uses kernel RB tree and interval tree support.
- Underpins typed wrappers like `xagino_bitmap` and likely AG/fsblock bitmap wrappers elsewhere in scrub repair.

Risks:
- Range arithmetic uses inclusive end (`last = start + len - 1`); callers must avoid zero-length misuse and overflow.
- `*_set` first clears overlap, then merges adjacent intervals; correctness depends on interval-tree lookup returning overlapping/adjacent extents as expected.
- `*_walk` forbids mutation during iteration by contract.

Study notes:
- These are sparse bitmaps optimized for metadata-repair extent sets, not dense bit arrays.
- `disunion` is the key “bitmap &= ~sub” primitive used throughout repair code to isolate stale metadata blocks.

## `sources/bpf-next/fs/xfs/scrub/bitmap.h`

Purpose: Public API for sparse 32-bit and 64-bit interval bitmaps used throughout scrub/repair.

Important symbols/configuration:
- Defines `struct xbitmap64` and `struct xbitmap32`.
- Exposes full mutation/query API and callback typedefs `xbitmap64_walk_fn` / `xbitmap32_walk_fn`.
- Documents iterator return semantics, especially the special `-ECANCELED` convention.

Dependencies/integration:
- Consumed by typed wrappers and repair modules that need extent sets over AG blocks, fsblocks, or aginos.

Risks:
- API assumes callers understand interval semantics and non-modification during walks.
- Length type is unsigned; zero-length calls are not described as valid.

Study notes:
- Read this header first to understand the repair modules’ bitmap abstractions before diving into `bitmap.c`.

## `sources/bpf-next/fs/xfs/scrub/bmap.c`

Purpose: Scrubs inode fork block mappings for data, attr, and CoW forks by validating fork format, bmap/bmbt records, cross-referencing rmaps, and optionally checking rmaps back against mappings.

Important symbols/configuration:
- `xchk_setup_inode_bmap` acquires inode/IO/MMAP locks, drains DIO, flushes dirty pages, optionally breaks layouts and invalidates pagecache for repair, then allocates scrub transaction.
- `struct xchk_bmap_info` tracks fork type, realtime/shared status, cursor state, and whether extent cache was loaded.
- `xchk_bmap_btree` validates on-disk bmap btree structure and compares records against in-core extent cache.
- `xchk_bmap_iext_iter` merges adjacent contiguous incore extents for efficient xref checks and may mark the inode for preening if mappings could be represented more compactly.
- `xchk_bmap_iextent_xref` / `_rt_iextent_xref` validate ownership, free-space exclusion, inode-chunk exclusion, rmap match, shared/CoW state.
- `xchk_bmap_check_rmaps` scans all AGs or rtgroups to ensure “empty-looking” forks really have no rmaps.

Dependencies/integration:
- Uses inode extent APIs (`xfs_iext_*`, `xfs_iread_extents`), bmap btree cursors, rmap/refcount cross-reference helpers, rtgroup helpers, and scrub health/zapped-file checks.
- Integrates with fork-specific entrypoints `xchk_bmap_data`, `xchk_bmap_attr`, `xchk_bmap_cow`.

Risks:
- Fork-format handling is nuanced: attr/data/CoW forks allow different formats and different unwritten/shared semantics.
- Reverse-checking rmaps is only enabled for suspicious empty forks; false assumptions there affect zapped-fork detection.
- Shared data-fork extents on reflink inodes require range-based rmap lookup rather than exact single-owner lookup.

Study notes:
- The scrub flow is: verify btree if present, then walk the in-core extent map unconditionally, then optionally sweep rmaps to prove emptiness cases.
- The merged-iext iterator is a key optimization and changes how rmap exact-match checks are reasoned about.

## `sources/bpf-next/fs/xfs/scrub/bmap_repair.c`

Purpose: Repairs inode data/attr fork block mappings by reconstructing mappings from rmaps, building a new extents/btree fork, updating inode counters/flags, and reaping old bmbt blocks.

Important symbols/configuration:
- `struct xrep_bmap` holds staged old bmbt blocks, new fork builder, recovered bmap records, block counts, fork type, reflink decision state, and unwritten policy.
- `xrep_bmap_find_mappings` scans all rtgroups and AGs, harvesting relevant rmaps into `bmap_records` and old bmbt block bitmaps; `xrep_bmap_find_delalloc` preserves in-core delalloc reservations.
- `xrep_bmap_from_rmap` converts rmaps into one or more `xfs_bmbt_rec` entries, splitting at `XFS_MAX_BMBT_EXTLEN`.
- `xrep_bmap_build_new_fork` sorts mappings, initializes staged inode fork, chooses extents vs btree format, bulk-loads if needed, commits staged root, and resets inode counters.
- `xrep_bmap_reset_counters` updates `i_nblocks`, optional reflink flag, and dquot block counts based on new vs old bmbt block usage.
- Entry points: `xrep_bmap_data`, `xrep_bmap_attr`.

Dependencies/integration:
- Requires `rmapbt`; for rt data also leverages `rtrmapbt`.
- Uses `xfsb_bitmap`, `xfarray`, `xrep_newbt`, quota updates, staged btree helpers, and reap helpers.
- Depends on caller having appropriate inode locking/transaction context; it explicitly joins `sc->ip` to the transaction before commit.

Risks:
- Repair infers mapping truth from rmaps; if rmaps are wrong, rebuilt file mappings will also be wrong.
- Reflink handling is conditional and fork-specific; `RLS_UNKNOWN` triggers refcount scans to decide whether the inode reflink flag must be set.
- Attr fork repair through this file only handles extent/btree forks; local-format attr repair is delegated elsewhere.

Study notes:
- This file mirrors the generic repair pattern seen in other modules: scan authoritative metadata, stage new structure, atomically install it, then reap old blocks.
- Watch how it separates “real mappings” from delalloc placeholders so that on-disk rebuild and in-core fork reconstruction stay consistent.
