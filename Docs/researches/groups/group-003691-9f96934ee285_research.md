## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount.c`
- Purpose: implements refcount btree record lookup/update plus the higher-level algorithms that increase/decrease shared-block refcounts, track CoW staging extents, and recover leftover CoW reservations after crash.
- Important symbols: `xfs_refcount_lookup_{le,ge,eq}`, `xfs_refcount_get_rec`, `xfs_refcount_insert`, `xfs_refcount_adjust`, `xfs_refcount_split_extent`, `xfs_refcount_merge_extents`, `xfs_refcount_adjust_extents`, `xfs_refcount_finish_one`, `xfs_rtrefcount_finish_one`, `xfs_refcount_find_shared`, `xfs_refcount_recover_cow_leftovers`.
- Core logic: adjustment is a split/merge/modify pipeline. It first splits records crossing range boundaries, then tries left/center/right merges if post-adjustment refcounts match, then walks interior extents and updates/deletes/inserts synthetic refcount==1 gaps as needed. Shared extents live in `XFS_REFC_DOMAIN_SHARED`; CoW staging extents live in `XFS_REFC_DOMAIN_COW`.
- Dependencies: generic btree cursor APIs, AG/rtgroup geometry validation, deferred intent machinery, extent-free scheduling, reflink/rmap integration (`xfs_rmap_alloc_extent`, `xfs_rmap_free_extent`), transaction log reservation accounting, and trace/error-health helpers.
- Integration role: this is the runtime bridge between reflink semantics and on-disk refcount metadata. Deferred refcount intents created by higher layers are finished here, and CoW allocation/free paths also update rmap state so ownership and refcount views stay aligned.
- Risks: cursor positioning is delicate after delete/update; `xfs_refcount_still_have_space` is explicitly heuristic and controls transaction continuation; CoW records must never merge with shared records; many paths synthesize refcount-1 gaps, so boundary correctness matters; corruption handling is aggressive and marks trees sick on invariant violations.
- Study notes: follow the documented ASCII-art algorithm comments, then trace `xfs_refcount_finish_one` and `xfs_refcount_adjust_cow`; the “domain” bit in startblock encoding is central to understanding why shared and CoW records can coexist in one tree.

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount.h`
- Purpose: public interface and invariants for refcount operations and deferred refcount intents.
- Important symbols: `xfs_refcount_encode_startblock`, `enum xfs_refcount_intent_type`, `struct xfs_refcount_intent`, `xfs_refcount_check_domain`, `XFS_REFCOUNT_ITEM_OVERHEAD`, query/update function prototypes, cache lifecycle APIs.
- Key configuration/invariants: domain is encoded into the high bit via `XFS_REFC_COWFLAG`; `xfs_refcount_check_domain` enforces that CoW records must have refcount 1 and shared records must have refcount >= 2.
- Dependencies: shared XFS types (`xfs_btree_cur`, `xfs_trans`, `xfs_rtgroup`, `xfs_perag`) and generic btree range-query helpers.
- Integration role: establishes the contract used by both refcount manipulation code and refcount btree implementation; deferred ops consumers/producers rely on the intent enum and `struct xfs_refcount_intent`.
- Risks: the comment in `xfs_refcount_encode_startblock` shows callers may pass sentinel `rc_domain == -1U` through generic range-query code, so code comparing domains must tolerate non-normal values carefully.
- Study notes: read this header first to understand domain encoding and the split between shared refcounts and CoW staging records.

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount_btree.c`
- Purpose: defines the refcount btree geometry, cursor ops, block allocation/free rules, verifier hooks, staged-tree commit, and reserve sizing.
- Important symbols: `xfs_refcountbt_ops`, `xfs_refcountbt_init_cursor`, `xfs_refcountbt_{alloc,free}_block`, `xfs_refcountbt_verify`, `xfs_refcountbt_compute_maxlevels`, `xfs_refcountbt_calc_reserves`, `xfs_refcountbt_commit_staged_btree`.
- Key implementation points: keys are ordered by encoded startblock only; high keys are computed as `start + blockcount - 1`; blocks are metadata-reserved AG allocations near the refcountbt area; verifier requires reflink support and checks per-AG level limits.
- Dependencies: generic btree framework, AGF accounting/logging, allocator helpers, AG health reporting, refcount header encoding (`xfs_refcount_encode_startblock`).
- Integration role: supplies the btree backend used by `xfs_refcount.c`; mount code uses its maxlevel/size computations for geometry and reservations; repair/rebuild paths use staged commit.
- Risks: ordering depends on encoded startblock, so shared vs CoW domain separation is implicit in the high bit; bad level accounting in AGF/perag would break verification; reserve estimation must leave enough room for tree growth during updates.
- Study notes: compare `init_key_from_rec`, `init_high_key_from_rec`, and `cmp_key_with_cur` to see the exact search key; the verifier paths show what on-disk corruption XFS treats as fatal.

## `sources/bpf-next/fs/xfs/libxfs/xfs_refcount_btree.h`
- Purpose: exposes refcount btree layout macros, cursor init, sizing, reserve, staging, and cache APIs.
- Important symbols: `XFS_REFCOUNT_BLOCK_LEN`, `XFS_REFCOUNT_{REC,KEY,PTR}_ADDR`, `xfs_refcountbt_init_cursor`, `xfs_refcountbt_maxrecs`, `xfs_refcountbt_calc_reserves`, `xfs_refcountbt_commit_staged_btree`.
- Dependencies: generic btree/block types plus mount/perag/transaction types.
- Integration role: shared by kernel code and userspace tooling; the address macros are explicitly noted as used from userspace even if not referenced locally.
- Risks: layout macros encode raw on-disk packing assumptions, so any structure-size change is ABI-sensitive.
- Study notes: useful as the quick map of refcountbt block layout before reading the `.c` verifier and comparator code.

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap.c`
- Purpose: implements reverse-mapping record lookup, validation, map/unmap/convert operations, deferred rmap intent finishing, overlapping reflink-aware variants, owner-count queries, and optional live update hooks.
- Important symbols: `xfs_rmap_lookup_{le,eq}`, `xfs_rmap_get_rec`, `xfs_rmap_insert`, `xfs_rmap_{map,unmap,convert}`, shared variants `*_shared`, `xfs_rmap_finish_one`, `__xfs_rmap_finish_intent`, `xfs_rmap_count_owners`, `xfs_rmap_has_other_keys`, intent-add helpers.
- Core logic: non-reflink or metadata rmaps can often update in place because only one owner exists per physical range; reflink data rmaps can overlap, so key-changing operations use delete+insert and specialized neighbor searches (`xfs_rmap_find_left_neighbor`, `xfs_rmap_lookup_le_range`) to avoid confusing adjacent owners.
- Dependencies: generic btree/rmap btree ops, allocator/freelist setup for deferred completion, inode/fork owner info, rtgroup support, hook framework under `CONFIG_XFS_LIVE_HOOKS`, trace/error/health code.
- Integration role: this is the ownership index for both data and metadata. Refcount CoW helpers call non-file owner updates with `XFS_RMAP_OWN_COW`; file mapping code queues rmap intents through `xfs_rmap_{map,unmap,convert}_extent`.
- Risks: reflink overlap makes cursor assumptions unsafe, hence the many shared-specific slow paths; special owners `XFS_RMAP_OWN_NULL` and `XFS_RMAP_OWN_UNKNOWN` loosen checks for growfs and EFI recovery and are easy to misuse; owner/offset/flag validation is strict and corruption-triggering.
- Study notes: start with `xfs_rmap_check_irec` and `xfs_rtrmap_check_irec` for record rules, then compare `xfs_rmap_map` vs `xfs_rmap_map_shared`, and `xfs_rmap_convert` vs `xfs_rmap_convert_shared`; the state-bit machine in convert paths is the densest logic in this subset.

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap.h`
- Purpose: public API, packing helpers, owner-info helpers, intent definitions, query interfaces, and hook declarations for reverse mapping.
- Important symbols: `xfs_rmap_ino_owner`, `xfs_rmap_ino_bmbt_owner`, `xfs_rmap_irec_offset_{pack,unpack}`, `xfs_owner_info_{pack,unpack}`, `enum xfs_rmap_intent_type`, `struct xfs_rmap_intent`, `struct xfs_rmap_matches`, constant owner infos such as `XFS_RMAP_OINFO_REFC` and `XFS_RMAP_OINFO_COW`.
- Key configuration/invariants: the packed offset field stores logical offset plus attribute/bmbt/unwritten flag bits; owner-info helpers intentionally do not encode unwritten state, which is passed separately through operation APIs.
- Dependencies: shared XFS owner/rmap types, btree cursors, perag/rtgroup types, optional live hooks.
- Integration role: defines the external contract used by file-mapping, refcount, and repair code to express rmap updates and queries.
- Risks: mixing packed offset bits with real offset values is error-prone; `xfs_rmap_should_skip_owner_update` treats `XFS_RMAP_OWN_NULL` as a control sentinel, not a real owner.
- Study notes: the helper layer here explains most of the strange comparisons in `xfs_rmap.c`; keep track of which bits are part of the rmap key and which are mere record attributes.

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap_btree.c`
- Purpose: implements the reverse-mapping btree backend, including AGFL-based block sourcing, overlapping-key geometry, verifiers, in-memory variant support, staged root commit, and reserve sizing.
- Important symbols: `xfs_rmapbt_ops`, `xfs_rmapbt_init_cursor`, `xfs_rmapbt_{alloc,free}_block`, `xfs_rmapbt_verify`, `xfs_rmapbt_compute_maxlevels`, `xfs_rmapbt_calc_reserves`, `xfs_rmapbt_mem_ops`, `xfs_rmapbt_mem_cursor`, `xfs_rmapbt_commit_staged_btree`.
- Key implementation points: ordering key is `[startblock, owner, offset-without-unwritten]`; the btree is marked `XFS_BTGEO_OVERLAPPING`, and non-leaf nodes store two keys per pointer (low/high interval bounds). On-disk blocks come from the AGFL, with reservation accounting via `xfs_ag_resv_*`.
- Dependencies: generic btree framework, AGFL alloc/free helpers, extent-busy tracking, AG reservation accounting, optional in-memory btree framework under `CONFIG_XFS_BTREE_IN_MEM`.
- Integration role: supplies the search/update substrate for `xfs_rmap.c` and also supports repair/scrub style in-memory rmap trees when configured.
- Risks: key comparison intentionally masks out unwritten state, so callers must not expect unwritten to participate in interval ordering; maxlevel computation changes when reflink is enabled because overlap can explode record count; AGFL coupling means freelist health is part of rmap update safety.
- Study notes: `ondisk_rec_offset_to_key`, `offset_keymask`, and the “2 keys per pointer” layout are the conceptual anchors; the comments around reflink maxlevel computation explain why rmapbt sizing differs from simpler btrees.

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap_btree.h`
- Purpose: exposes rmap btree block-layout macros and cursor/sizing/staging APIs, including in-memory rmap tree entry points.
- Important symbols: `XFS_RMAP_BLOCK_LEN`, `XFS_RMAP_{REC,KEY,HIGH_KEY,PTR}_ADDR`, `xfs_rmapbt_init_cursor`, `xfs_rmapbt_maxrecs`, `xfs_rmapbt_calc_reserves`, `xfs_rmapbt_mem_cursor`, `xfs_rmapbt_mem_init`.
- Dependencies: generic btree, transaction, mount, buffer, and in-memory tree types.
- Integration role: shared definition surface for kernel/userspace consumers of rmapbt layout and for code that builds staged or in-memory trees.
- Risks: the double-key node layout is part of the overlapping-btree ABI; address macros must stay consistent with structure packing.
- Study notes: this header makes the non-leaf format explicit: each pointer has paired low/high keys.

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtbitmap.c`
- Purpose: implements realtime bitmap/summary buffer verification, cached block access, free-space scans, bitmap/summary mutations, realtime extent freeing, free-extent queries, and bitmap/summary file initialization.
- Important symbols: `xfs_rtbuf_verify*`, `xfs_rtbitmap_read_buf`, `xfs_rtsummary_read_buf`, `xfs_rtfind_back`, `xfs_rtfind_forw`, `xfs_rtmodify_range`, `xfs_rtmodify_summary`, `xfs_rtfree_range`, `xfs_rtfree_extent`, `xfs_rtalloc_query_range`, `xfs_rtbitmap_blockcount`, `xfs_rtsummary_blockcount`, `xfs_rtfile_initialize_blocks`.
- Core logic: bitmap words represent free/allocated realtime extents, while summary blocks count free extents by size class and bitmap block. Freeing an extent updates the bitmap, discovers the surrounding free-run boundaries, decrements old summary entries for split remnants, and increments the merged free-run summary.
- Dependencies: realtime inode mappings (`xfs_bmapi_read/write`), transaction buffer I/O/logging, rtgroup metadata verification, busy-extent tracking, superblock free-extent accounting, optional RT feature gating via `CONFIG_XFS_RT`.
- Integration role: this is the low-level allocator metadata engine for realtime space. Refcount/rmap code interact with rtgroups elsewhere, but this file owns the bitmap/summary on-disk state and geometry math.
- Risks: dual-format handling for legacy realtime vs rtgroups changes header size, endianness, and checksum rules; bit/word/block boundary arithmetic is dense and off-by-one sensitive; many paths return `-ENOSYS` or `-EINVAL` when RT/zoned configurations do not support an operation.
- Study notes: follow `xfs_rtbuf_get` to see buffer caching, then `xfs_rtmodify_range` and `xfs_rtfree_range` for actual metadata updates; the forward/backward scan helpers are the core primitives reused everywhere.

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtbitmap.h`
- Purpose: defines realtime bitmap/summary helper types, geometry conversion helpers, raw word/info accessors, block-op selector, query callback types, and the RT public API surface.
- Important symbols: `struct xfs_rtalloc_args`, conversion helpers like `xfs_rtb_to_rtx`, `xfs_rgbno_to_rtx`, `xfs_rtx_to_rbmblock`, `xfs_rtx_to_rbmword`, raw accessors `xfs_rtbitmap_{get,set}word`, `xfs_suminfo_{get,add}`, `xfs_rtblock_ops`, `struct xfs_rtalloc_rec`.
- Key configuration/invariants: nearly every helper branches on `xfs_has_rtgroups(mp)` and sometimes `m_rtxblklog >= 0`, so geometry differs between legacy realtime and rtgroup mode; bitmap words and summary words use legacy native-endian vs rtgroup big-endian encodings.
- Dependencies: `xfs_rtgroup.h`, mount geometry fields, buffer op tables from the `.c` file, and `CONFIG_XFS_RT` feature gating.
- Integration role: acts as the arithmetic and access layer that lets higher-level RT allocator code stay mostly word/block agnostic.
- Risks: these helpers hide several format switches, so mixing legacy and rtgroup assumptions will silently break offsets or endianness; some “roundup” helpers still assume extent-size semantics even when the shift fast path is enabled.
- Study notes: keep this header open while reading `xfs_rtbitmap.c`; most of the scan/update code is only readable once the `rtx`/`rtb`/`rbmblock` conversion helpers are clear.
