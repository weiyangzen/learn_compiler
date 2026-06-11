## `sources/bpf-next/fs/xfs/scrub/btree.c`
- Purpose: generic XFS scrub walker for on-disk btrees. It validates ordering, parent/child key relationships, sibling links, block ownership, min-record rules, and then dispatches record-specific checking through `xchk_btree_rec_fn`.
- Key symbols: `__xchk_btree_process_error` normalizes operational/verifier errors into scrub flags; `xchk_btree_set_corrupt` / `_xref_set_corrupt` / `_set_preen` mark outcomes; `xchk_btree_rec`, `xchk_btree_key`, `xchk_btree_block_keys`, and `xchk_btree_block_check_siblings` enforce structural invariants.
- Traversal core: `xchk_btree()` allocates a variable-sized `struct xchk_btree`, loads the root, performs explicit level-by-level descent using `cur->bc_levels[level].ptr`, and calls `scrub_rec` for each leaf record.
- Dependencies: heavily coupled to `struct xfs_btree_cur` ops (`recs_inorder`, `keys_inorder`, `init_key_from_rec`, `get_minrecs`, etc.), buffer verification via `xchk_buffer_recheck`, and cross-reference helpers in `common.c` such as `xchk_ag_init_existing` and AG cursor setup in `sc->sa`.
- Integration role: this is the reusable backbone for many scrubbers; btree-specific scrubbers supply the cursor, owner info, and record callback while this file handles generic topology and metadata consistency checks.
- Risks: it treats verifier/media errors as scrub findings instead of fatal returns, so callers must inspect `sm_flags`; owner cross-checks for bnobt/rmapbt are deferred via `to_check` because self-xref can alias cursors; inode-rooted btrees have special-case minrecs/root-pointer logic, including a compatibility exception for historical attr-fork bmap layout bugs.
- Study notes: pay attention to the distinction between “corrupt in the scanned structure” (`CORRUPT`) and “cross-reference failure” (`XFAIL` / `XCORRUPT`), and to overlapping btrees where both low and high keys are validated.

## `sources/bpf-next/fs/xfs/scrub/btree.h`
- Purpose: public interface and per-walk state for the generic btree scrubber in `btree.c`.
- Key symbols: `xchk_btree_process_error`, `xchk_btree_xref_process_error`, `xchk_btree_set_corrupt`, `xchk_btree_xref_set_corrupt`, `xchk_btree_set_preen`, and `xchk_btree`.
- Core types: `xchk_btree_rec_fn` is the leaf-record callback; `struct xchk_btree` stores caller context (`sc`, `cur`, `scrub_rec`, `oinfo`, `private`) plus incremental ordering state (`lastrec`, `lastkey[]`) and deferred owner checks.
- Configuration detail: `lastkey[]` is a flexible array sized by `xchk_btree_sizeof(nlevels)`, with `nlevels - 1` entries because leaf records use `lastrec` instead.
- Dependencies: requires XFS btree cursor/record/key unions, `struct xfs_owner_info`, and Linux list support through members used by `btree.c`.
- Integration role: any scrubber that wants generic btree walking includes this header, allocates no state itself, and passes a callback plus opaque `private` pointer.
- Risks/study notes: `xchk_btree_sizeof` guards callers against stack overuse by encouraging heap allocation; callers must pass a sane `bc_nlevels` because the implementation trusts it for sizing.

## `sources/bpf-next/fs/xfs/scrub/common.c`
- Purpose: shared scrub infrastructure for error handling, outcome flagging, AG/rtgroup setup, transaction setup, inode acquisition, xref gating, metadata buffer re-verification, and several helper queries.
- Error model: `__xchk_process_error` and `__xchk_fblock_process_error` convert verifier/media errors into scrub flags and traces, while preserving runtime failures like `ENOMEM`; `ECANCELED` is treated as “stop early, but do not return error”.
- Outcome helpers: `xchk_*_set_corrupt`, `_xref_set_corrupt`, `_set_preen`, `_set_warning`, and `xchk_set_incomplete` centralize scrub result flagging and tracing.
- AG/rtgroup lifecycle: `xchk_ag_read_headers`, `xchk_perag_drain_and_lock`, `xchk_ag_btcur_init/free`, `xchk_rtgroup_init/lock/free` coordinate header buffers, btree cursors, and intent-drain synchronization needed for consistent cross-references.
- Inode handling: `xchk_iget_for_scrubbing`, `xchk_iget_agi`, `xchk_install_*_inode`, `xchk_setup_inode_contents`, and `xchk_irele` carefully avoid deadlocks with inode allocation/reclaim and transaction constraints.
- Cross-reference control: `xchk_should_check_xref` disables further xref work after corruption or xref failure and tears down broken xref cursors instead of aborting the main scrub.
- Integration role: nearly every scrubber depends on this file for setup/teardown policy, consistent error semantics, and safe lock/transaction patterns.
- Risks: this file encodes many subtle concurrency contracts, especially around AG intent draining, inode cache races, and dropping `I_DONTCACHE` on release during transactions; misuse of these helpers can turn scrub into a deadlock source.
- Study notes: the realtime support mirrors AG logic but is conditionally compiled under `CONFIG_XFS_RT`; `xchk_metadata_inode_forks` shows how higher-level scrubbers compose sub-scrubs and extra invariants for metadata inodes.

## `sources/bpf-next/fs/xfs/scrub/common.h`
- Purpose: declarations and inline policy helpers for the shared scrub infrastructure implemented in `common.c`.
- Important APIs: transaction setup/cancel, generic and file-block error processing, AG/rtgroup setup, inode setup/locking, xref gating, buffer recheck, inode counting, and metadata-fork helpers.
- Compile-time configuration: many helpers are conditionally exposed or stubbed under `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA`, which keeps scrub call sites simple while making unsupported paths fail cleanly.
- Important inline policies: `xchk_setup_nothing`, `xchk_ag_init_existing`, `xchk_iget_safe`, `xchk_skip_xref`, `xchk_needs_repair`, `xchk_could_repair`, and `xchk_need_intent_drain`.
- Dependencies: ties scrub code to `struct xfs_scrub`, AG/rtgroup context structs, cursor types, scrub metadata flags, and repair-side flags such as `XREP_ALREADY_FIXED`.
- Integration role: this header is the contract layer used across the scrub and repair subtree; it defines the canonical way to acquire state before touching AGs, inodes, or realtime metadata.
- Risks/study notes: callers should understand the difference between “cannot scrub here” stubs like `xchk_setup_nothing` and real corruption; `xchk_skip_xref` means later cross-reference checks silently disappear once corruption is already known.

## `sources/bpf-next/fs/xfs/scrub/cow_repair.c`
- Purpose: repairs in-core CoW fork mappings by replacing unwritten staging extents whose on-disk refcount/rmap state is missing, shared, or cross-linked.
- Core state: `struct xrep_cow` tracks bad file-offset ranges (`xoff_bitmap`), old blocks to reap later (`xfsb_bitmap` or `xrtb_bitmap`), the current CoW extent record, and refcount scan position (`irec_startbno`, `next_bno`).
- Detection path: `xrep_cow_find_bad` and `xrep_cow_find_bad_rt` scan refcountbt and rmapbt for each unwritten CoW extent, marking file ranges that are shared, missing `XFS_REFC_DOMAIN_COW` staging records, or covered by non-`OWN_COW` rmaps.
- Repair path: `xrep_cow_replace_range` allocates replacement staging extents with `xrep_cow_alloc` or `_alloc_rt`, rewrites the in-core extent list via `xrep_cow_replace_mapping`, commits deferred refcount work, and remembers old blocks for later reaping.
- Dependencies: uses AG or realtime-group repair setup (`xrep_ag_init`, `xrep_rtgroup_init`), bitmap helpers, refcount/rmap query APIs, deferred-ops completion, and reap helpers for old blocks.
- Integration role: this is a specialized repair for `XFS_COW_FORK`; it does not rebuild an on-disk btree, but instead reconciles volatile inode state against authoritative shared-block metadata.
- Risks: written CoW extents and delalloc extents are intentionally skipped because they cannot be safely remapped here; big realtime allocation files are unsupported; repair correctness depends on holding inode locks so mappings do not change mid-scan.
- Study notes: the design assumes refcountbt owns CoW staging extents on disk, so inode fork state is repaired to match refcount/rmap reality, not vice versa.

## `sources/bpf-next/fs/xfs/scrub/dab_bitmap.h`
- Purpose: thin type-safe wrapper around `xbitmap32` for directory/attribute block numbers (`xfs_dablk_t`).
- Key symbols: `struct xdab_bitmap`, `xdab_bitmap_init`, `xdab_bitmap_destroy`, `xdab_bitmap_set`, and `xdab_bitmap_test`.
- Dependencies: relies entirely on lower-level `xbitmap32_*` helpers and the `xfs_dablk_t` / `xfs_extlen_t` types.
- Integration role: provides scrub/repair code a strongly named bitmap type for DA block space without changing underlying storage mechanics.
- Risks/study notes: there is no custom logic here; behavior and limits come directly from `xbitmap32`, so any semantic assumptions must be validated in that lower layer.

## `sources/bpf-next/fs/xfs/scrub/dabtree.c`
- Purpose: generic scrub walker for XFS dir/attr DA btrees, including node blocks, attr leaves, dir leafn, and dir leaf1 blocks.
- Error/outcome handling: `xchk_da_process_error`, `xchk_da_set_corrupt`, and `xchk_da_set_preen` mirror the common scrub policy but report corruption in file-fork block coordinates.
- Verification strategy: `xchk_da_btree_buf_ops` multiplexes verifier callbacks so the scrubber can read mixed DA node and leaf1/leafn formats through one buffer interface.
- Structural checks: `xchk_da_btree_hash` enforces sorted hashes and parent upper-bound rules; `xchk_da_btree_ptr_ok` checks address bounds; sibling validation is done with `xfs_da3_path_shift` in `xchk_da_btree_block_check_sibling`.
- Traversal core: `xchk_da_btree_block` loads and interprets each block, validates owner, siblings, magic, levels, and parent hash expectations; `xchk_da_btree()` performs depth-first traversal and calls a caller-supplied record callback for leaves.
- Dependencies: relies on `xfs_da_state`, DA args/geometry, dir/attr buffer readers, DA verifiers/header decoders, and scrub buffer recheck support from `common.c`.
- Integration role: directory and xattr scrubbers reuse this walker to validate shared DA tree mechanics while implementing leaf-record-specific checks elsewhere.
- Risks: the walker assumes extents-backed DA structures only; attr trees cannot be absent, but data-fork leaf trees may legitimately be missing; `tree_level` tracking is subtle and corruption-sensitive.
- Study notes: leaf1 handling is the main specialization here because standard DA code does not treat leaf1 as a general DA tree block.

## `sources/bpf-next/fs/xfs/scrub/dabtree.h`
- Purpose: public interface and context definition for DA btree scrubbing.
- Core type: `struct xchk_da_btree` packages DA args, per-level hash and record-count tracking, traversal state, fork/block bounds, current tree level, scrub context, and opaque caller data.
- Callback model: `xchk_da_btree_rec_fn` lets higher-level scrubbers inspect leaf records while reusing the generic traversal in `dabtree.c`.
- Important APIs: `xchk_da_process_error`, `xchk_da_set_corrupt`, `xchk_da_set_preen`, `xchk_da_btree_hash`, and `xchk_da_btree`.
- Dependencies: tied to `xfs_da_args`, `xfs_da_state`, `XFS_DA_NODE_MAXDEPTH`, and scrub context types.
- Integration role: this is the shared contract for directory and attribute scrub code that wants DA topology checks.
- Risks/study notes: the header contains a duplicate declaration of `xchk_da_set_preen`; harmless to C compilation, but it is a small hygiene issue worth noting during code study.

## `sources/bpf-next/fs/xfs/scrub/dir.c`
- Purpose: directory scrubber that validates directory btree/hash structure, free-space metadata, name lookup behavior, child inode/type consistency, and parent-pointer backlinks.
- Setup and entry points: `xchk_setup_directory` optionally prepares repair state, then uses `xchk_setup_inode_contents`; `xchk_directory` is the main scrub flow.
- Directory entry validation: `xchk_dir_actor` checks inode number plausibility, name syntax, `.`/`..` semantics, hash lookup consistency through `xchk_dir_lookup`, child inode fetchability, filetype correctness, and optional parent-pointer backlink presence.
- DA-tree integration: `xchk_dir_rec` is the `xchk_da_btree` leaf callback for directory leaf blocks, validating hash order, dataptr mapping, data-block contents, entry tags, and recomputed name hashes.
- Free-space validation: `xchk_directory_data_bestfree`, `xchk_directory_leaf1_bestfree`, `xchk_directory_free_bestfree`, and `xchk_directory_blocks` verify bestfree arrays and free-block summaries against actual data/free blocks.
- Parent-pointer slow path: deferred dirents are stored in `xfarray`/`xfblob` when child locking fails; `xchk_dir_finish_slow_dirents` revalidates and checks them later after lock cycling.
- Dependencies: depends on DA scrubber, readdir helpers, parent-pointer lookup, temp storage helpers (`xfarray`, `xfblob`), inode lookup helpers from `common.c`, and directory-format readers.
- Risks: correctness under concurrency depends on revalidation when locks are dropped; zapped directories are treated as structurally unrecoverable during scrub; cross-tree references between metadata and normal directories are explicitly forbidden.
- Study notes: `xchk_dir_looks_zapped` is a key compatibility predicate used elsewhere to defer deeper checks until fork repair rebuilds the directory structure.

## `sources/bpf-next/fs/xfs/scrub/dir_repair.c`
- Purpose: rebuilds a corrupted directory by salvaging entries into a temporary directory, then atomically exchanging directory data forks; with parent pointers enabled, it prefers reconstructing from filesystem-wide parent-pointer scans.
- Main state: `struct xrep_dir` owns staged dirent storage (`xfarray` + `xfblob`), tempdir exchange state (`xrep_tempexch`), parent-scan/adoption state, counters, and reusable `xfs_da_args`.
- Salvage path: `xrep_dir_recover_sf`, `xrep_dir_recover_data`, and `xrep_dir_recover_dirblock` extract plausible entries from shortform or block/data directory contents; `xrep_dir_flush_stashed` periodically replays staged entries to the tempdir to cap memory use.
- Parent-pointer path: `xrep_dir_scan_dirtree` scans all files for parent pointers and child dirents relevant to the target directory, with `xrep_dir_live_update` capturing concurrent dirent changes for replay into the tempdir.
- Replay/exchange: `xrep_dir_replay_update` applies staged add/remove operations to the tempdir under real directory locking/transactions; `xrep_dir_swap` and `xrep_dir_rebuild_tree` finalize dotdot, normalize fork formats, exchange mappings, fix link counts, and reset the tempdir.
- Adoption/orphanage: if no parent is found, the rebuilt directory can be attached to the orphanage via `xrep_dir_move_to_orphanage`; parent selection and dotdot handling are carefully separated from content reconstruction.
- Dependencies: relies on tempfile/orphanage/findparent/adoption helpers, atomic mapping exchange support, dirent hooks, xattr listing, readdir, reap helpers, and many transaction/locking helpers from `common.c`.
- Risks: this code intentionally drops and reacquires locks/transactions many times, so correctness depends on live-update capture and revalidation; repair requires `rmapbt` and `exchange_range` support; corrupted/zapped directories or parent pointers can force cancellation or incomplete repair.
- Study notes: the code chooses one reconstruction source: raw dirent salvage when parent pointers are absent, or parent-pointer-driven reconstruction when they are available.

## `sources/bpf-next/fs/xfs/scrub/dirtree.c`
- Purpose: validates directory-tree structure using parent pointers, looking for loops, multiple parents, disconnected directories, and stale scan results caused by concurrent renames.
- Core model: each parent pointer out of the scanned directory becomes a `struct xchk_dirpath`; the scrubber walks each path upward toward the tree root, recording names and visited inodes in `xfarray`/`xfblob` plus `xino_bitmap`.
- Important functions: `xchk_dirtree_find_paths_to_root` builds and repeatedly re-walks paths until stable; `xchk_dirpath_walk_upwards` / `xchk_dirpath_step_up` perform the actual ascent; `xchk_dirtree_evaluate` summarizes outcomes.
- Concurrency handling: `xchk_dirtree_live_update` installs a dirent hook and invalidates scans if a concurrent directory update touches any recorded path; scans restart on `stale` instead of trusting old path data.
- Validation rules: parent pointers must reference live directories in the same tree, with matching generation numbers, nonzero link counts, and sane upward parent chains; root/self-parent/multi-parent cases are encoded as path outcomes.
- Dependencies: requires parent-pointer xattrs, directory hooks, inode locking helpers, `xfarray`/`xfblob`, inode bitmaps, and `xchk_xattr_walk`; setup enables `XCHK_FSGATES_DIRENTS`.
- Integration role: this is the structural checker that feeds dirtree repair, distinct from ordinary directory-content scrub.
- Risks: the algorithm assumes parent pointers are present and usable; zapped xattrs force incompleteness; because the VFS can move directories without parent IOLOCK coordination, correctness depends on ILOCK plus hook-based invalidation.
- Study notes: `xchk_dirtree_parentless` defines the only legitimate no-parent cases here: root directories and already-unlinked directories.

## `sources/bpf-next/fs/xfs/scrub/dirtree.h`
- Purpose: shared data structures and declarations for directory-tree validation and repair.
- Core types: `struct xchk_dirpath_step` stores one upward parent-link step; `struct xchk_dirpath` stores one candidate parent chain and its outcome; `struct xchk_dirtree` stores scan-wide state, hook state, scratch buffers, recorded paths, and stale/aborted flags.
- Outcome model: `enum xchk_dirpath_outcome` spans scrub states (`SCANNING`, `DELETE`, `CORRUPT`, `LOOP`, `STALE`, `OK`) and repair-progress states (`DELETING`, `DELETED`, `ADOPTING`, `ADOPTED`).
- Evaluation summary: `struct xchk_dirtree_outcomes` counts bad/suspect/good paths and whether orphanage adoption is needed.
- Dependencies: tied to parent-pointer types, adoption helpers, directory hooks, `xfarray`, `xfblob`, inode bitmaps, and list management.
- Integration role: both scrub and repair sides share this state machine and path representation, which keeps loop detection and loop repair aligned.
- Risks/study notes: path steps are stored globally in sequential order and referenced by indices, so truncation/reset discipline matters; `scan_ino` exists specifically because hooks may outlive `sc->ip` references during teardown.

## `sources/bpf-next/fs/xfs/scrub/dirtree_repair.c`
- Purpose: repairs directory-tree structural problems by deleting unwanted incoming directory links to the target directory and optionally reattaching it to the orphanage.
- Decision logic: `xrep_dirtree_decide_fate` evaluates path outcomes from `dirtree.c` and chooses whether to delete all paths, keep one good/suspect path, or request orphanage adoption.
- Unlink path repair: `xrep_dirtree_delete_path` prepares the first path step, drops scan resources, and calls `xrep_dirtree_unlink`, which removes the parent dirent, fixes link counts, updates dotdot when needed, removes the parent pointer, fires dirent hooks, and purges the dcache entry.
- Adoption path: `xrep_dirtree_move_to_orphanage` and `xrep_dirtree_adopt` coordinate orphanage locking, transaction allocation, live-update-visible faux path creation, and `xrep_adoption_move`.
- Concurrency model: like the scrubber, repair treats `stale` as authoritative and restarts scans when live updates invalidate recorded paths.
- Dependencies: uses orphanage/adoption helpers, dir update hooks, readdir/path storage shared with `dirtree.h`, common transaction helpers, and parent-pointer removal APIs.
- Integration role: this is the corrective counterpart to `dirtree.c`; it consumes recorded path state rather than rescanning directory data itself.
- Risks: deletion/adoption requires careful IOLOCK/ILOCK ordering across parent, child, and orphanage; if path data become stale mid-repair, work aborts and restarts; correctness assumes link-count scrub/repair has already run or will not be contradicted.
- Study notes: the repair only acts on links pointing to `sc->ip`; it does not attempt broader graph surgery higher in the ancestor chain.

## `sources/bpf-next/fs/xfs/scrub/dqiterate.c`
- Purpose: iterator over quota records that merges on-disk quota-file mappings with incore dquot cache state so scrub/repair can visit all relevant dquots efficiently.
- Cursor state: `xchk_dqiter_init` seeds `struct xchk_dqiter` with scrub context, dqtype, quota inode, next id, and an invalid cached mapping.
- Mapping logic: `xchk_dquot_iter_revalidate_bmap` refreshes the cached data-fork extent covering the current dquot id, keyed by `if_seq`; `xchk_dquot_iter_advance_bmap` skips holes to the next real extent.
- Cache logic: `xchk_dquot_iter_advance_incore` finds the next incore dquot id via the quota radix tree, which matters when repair has removed on-disk mappings but cached dquots still exist.
- Iteration API: `xchk_dquot_iter` chooses the minimum of next on-disk and next incore ids, fetches the dquot with `xfs_qm_dqget`, advances `cursor->id`, and returns `1`, `0`, or negative errno.
- Dependencies: quota inode lookup, quota layout parameters (`qi_dqperchunk`), data-fork bmap lookups, radix-tree dquot cache, and transaction-safe inode map locking.
- Integration role: this is a lower-level traversal primitive for scrub/repair code operating on quota metadata without having to understand sparse quota files or cache-vs-disk divergence.
- Risks/study notes: the iterator assumes monotonic ids and a valid quota file layout; several `ASSERT`-guarded corruption checks reflect that holes/mappings beyond `XFS_DQ_ID_MAX` are expected end conditions, while unexpected gaps inside a supposedly covering mapping are corruption.
