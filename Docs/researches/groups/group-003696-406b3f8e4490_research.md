## `sources/bpf-next/fs/xfs/scrub/nlinks.c`
- Purpose: implements live link-count scrub for the whole XFS filesystem in two phases: collect observed parent/backref/child counts into shadow state, then compare those observations against live inode `i_nlink` values.
- Important symbols: `xchk_setup_nlinks`, `xchk_nlinks_setup_scan`, `xchk_nlinks_collect`, `xchk_nlinks_compare`, `xchk_nlinks_live_update`, and `xchk_nlinks_update_incore`; `careful_add` saturates counters at `U32_MAX` to preserve comparison semantics even if precision is lost.
- Dependencies/integration: relies on `xfarray` sparse storage for per-inode `struct xchk_nlink`, `xchk_iscan` for full-inode walks plus “already scanned” tracking, `xfs_dir_hook_*` for live dirent updates, `xchk_dir_walk` / `xchk_xattr_walk` for forward links and parent pointers, and scrub transaction helpers that switch between empty and real transactions during long scans.
- Risks/study notes: correctness depends heavily on incomplete-scan handling and abort propagation; hook failures call `xchk_iscan_abort`, and many paths force `XFS_SCRUB_OFLAG_INCOMPLETE` to prevent repair from consuming partial data. Locking is subtle: scanner uses inode ILOCK/IOLOCK while live updates serialize on `xnc->lock`, and parent-pointer-enabled filesystems change how `..` backrefs are counted.

## `sources/bpf-next/fs/xfs/scrub/nlinks.h`
- Purpose: defines the in-core data structures shared by nlink scrub and repair.
- Important symbols: `struct xchk_nlink_ctrs` holds scrub context, sparse counter array, mutex, dual `xchk_iscan` cursors, dirent hook, orphanage adoption state, and reusable name buffer; `struct xchk_nlink` splits observations into `parents`, `backrefs`, `children`, plus state flags.
- Dependencies/integration: `xchk_nlink_total` computes effective link count as `parents + children + dot-for-linked-dir`, matching the collection model used in `nlinks.c` and repair logic in `nlinks_repair.c`.
- Risks/study notes: the model deliberately separates backrefs from link-count total, so directory consistency checks use `children == backrefs` in addition to `i_nlink` equality. Flags (`WRITTEN`, `COMPARE_SCANNED`, `DIRTY`) are important to avoid treating sparse-array zeroes as initialized records.

## `sources/bpf-next/fs/xfs/scrub/nlinks_repair.c`
- Purpose: repairs inode link counts using the live shadow counts left behind by scrub, optionally reattaching orphaned files to `/lost+found`.
- Important symbols: `xrep_setup_nlinks`, `xrep_nlinks_repair_inode`, `xrep_nlinks_is_orphaned`, `xrep_nlinks_iunlink_remove`, and top-level `xrep_nlinks`; it updates unlinked-list membership and `i_nlink`, and may invoke orphanage adoption before recalculating totals.
- Dependencies/integration: consumes `struct xchk_nlink_ctrs` from scrub, uses `xfarray_load_sparse` under `xnc->lock`, integrates with orphanage helpers (`xrep_orphanage_*`, `xrep_adoption_*`), and uses per-inode repair transactions with proper XFS IOLOCK/ILOCK ordering.
- Risks/study notes: repair is disabled for `!xfs_has_ftype` because directory child-link counts are otherwise ambiguous. There is an explicit “unfixable” path for non-directories with observed `children != 0`, and the function intentionally tolerates no-op outcomes when resource acquisition or concurrency makes a full fix unsafe.

## `sources/bpf-next/fs/xfs/scrub/off_bitmap.h`
- Purpose: thin typed wrapper around `xbitmap64` for file offsets (`xfs_fileoff_t` / `xfs_filblks_t`).
- Important symbols: `struct xoff_bitmap` and inline wrappers `xoff_bitmap_init`, `destroy`, `set`, `walk`.
- Dependencies/integration: depends entirely on generic `xbitmap64_*`; this header exists to make call sites type-specific and less error-prone in scrub/repair code.
- Risks/study notes: no local validation or locking; semantics are whatever `xbitmap64` provides. It is purely an adapter layer.

## `sources/bpf-next/fs/xfs/scrub/orphanage.c`
- Purpose: manages the online-repair orphanage (`/lost+found`) and implements “adoption” moves that reconnect orphaned files into the directory tree.
- Important symbols: `xrep_orphanage_create`, `xrep_chown_orphanage`, `xrep_orphanage_iolock_two`, `xrep_adoption_trans_alloc`, `xrep_adoption_compute_name`, `xrep_adoption_move`, `xrep_adoption_trans_roll`.
- Dependencies/integration: mixes VFS dentries (`d_find_alias`, `start_creating_noperm`, `vfs_mkdir`) with XFS transaction/quota logic, parent-pointer updates (`xfs_parent_addname`), directory edits (`xfs_dir_createname`, `xfs_dir_replace`), and dirent hooks (`xfs_dir_update_hook`) so live scanners can observe the move.
- Risks/study notes: concurrency and dcache coherence are central; code checks for unexpected positive dentries, invalidates dentries after adoption, and must juggle IOLOCK/ILOCK rules around both child and orphanage. Adoption also reserves quota/space for the orphanage and possibly the child `..` rewrite.

## `sources/bpf-next/fs/xfs/scrub/orphanage.h`
- Purpose: exposes orphanage and adoption APIs, with online-repair feature gating.
- Important symbols: `xrep_orphanage_try_create`, lock helpers, `xrep_orphanage_can_adopt`, and `struct xrep_adoption`, which carries target name, parent-pointer args, reservation sizes, and `bump_child_nlink`.
- Dependencies/integration: ties scrub/repair code to orphanage support without forcing all callers to understand dcache or transaction details; when `CONFIG_XFS_ONLINE_REPAIR` is off, most functionality compiles away.
- Risks/study notes: `xrep_orphanage_try_create` deliberately treats `-ENOENT`, `-ENOTDIR`, and `-ENOSPC` as soft failures, meaning repair may continue without adoption capability. Callers must handle “orphanage unavailable” as normal.

## `sources/bpf-next/fs/xfs/scrub/parent.c`
- Purpose: scrubs parent relationships, either by validating `..` against a parent directory on legacy filesystems or by cross-checking parent-pointer xattrs against forward dirents on parent-pointer filesystems.
- Important symbols: `xchk_parent`, `xchk_parent_validate`, `xchk_parent_pptr`, `xchk_parent_scan_attr`, `xchk_parent_finish_slow_pptrs`, `xchk_parent_count_pptrs`, `xchk_pptr_looks_zapped`.
- Dependencies/integration: uses `xchk_dir_walk`, `xchk_dir_lookup`, `xchk_xattr_walk`, `xfs_parent_from_attr`, `xfarray`/`xfblob` staging for deferred revalidation, and explicit lock-cycling helpers when parent directories cannot be locked immediately.
- Risks/study notes: parent-pointer validation is concurrency-sensitive; deferred parent pointers may need revalidation after dropping ILOCK. `xchk_pptr_looks_zapped` is important because inode/ifork repair can temporarily zero attr-fork state, and parent-pointer scrub must treat that as “postpone” instead of “corrupt”.

## `sources/bpf-next/fs/xfs/scrub/parent_repair.c`
- Purpose: repairs directory parent relationships: legacy mode reconstructs `..`, parent-pointer mode rebuilds the full parent-pointer xattr set in a tempfile and atomically swaps attr forks.
- Important symbols: `xrep_setup_parent`, `xrep_parent_scan_dirtree`, `xrep_parent_live_update`, `xrep_parent_replay_updates`, `xrep_parent_copy_xattrs`, `xrep_parent_finalize_tempfile`, `xrep_parent_rebuild_tree`, `xrep_parent_set_nondir_nlink`.
- Dependencies/integration: combines findparent scanning, live dirent hooks, temp-file exchange (`xrep_tempexch`, `xrep_xattr_swap`), orphanage adoption, xattr salvage/replay via `xfarray`/`xfblob`, and final non-directory nlink repair based on rebuilt parent pointers.
- Risks/study notes: this file has the densest concurrency story in the group. It intentionally drops/reacquires locks and transactions during long scans and attr-copy flushing, detects stale parent-pointer updates via `saw_pptr_updates`, and may restart xattr copying without opportunistic flushes if live updates race with salvage.

## `sources/bpf-next/fs/xfs/scrub/quota.c`
- Purpose: scrubs a single quota file/type by validating quota-file extent structure and then inspecting every dquot for internal consistency.
- Important symbols: `xchk_quota_to_dqtype`, `xchk_setup_quota`, `xchk_quota_data_fork`, `xchk_quota_item_bmap`, `xchk_quota_item`, `xchk_quota`.
- Dependencies/integration: depends on quota enablement flags, `xchk_metadata_inode_forks`, direct dquot iteration (`xchk_dqiter`, `xchk_dquot_iter`), quota-file bmapi lookups, and resource/timer checks against filesystem-wide limits and counters.
- Risks/study notes: quota scrub distinguishes corruption from warning-level conditions; e.g. over-large hardlimits warn, softlimit > hardlimit corrupts. It explicitly unlocks the quota inode after fork checks because normal dquot iteration obeys quota subsystem locking, not scrub’s inode lock regime.

## `sources/bpf-next/fs/xfs/scrub/quota.h`
- Purpose: declares quota scrub helpers and the dquot iterator cursor state.
- Important symbols: `xchk_quota_to_dqtype`, `struct xchk_dqiter`, `xchk_dqiter_init`, `xchk_dquot_iter`.
- Dependencies/integration: `xchk_dqiter` caches quota-file mapping state (`bmap`, `if_seq`, `quota_ip`) so scrub/repair code can iterate dquots efficiently across multiple files.
- Risks/study notes: the iterator’s stale-mapping detection via `if_seq` is important because quota-file mappings can change during repair paths.

## `sources/bpf-next/fs/xfs/scrub/quota_repair.c`
- Purpose: repairs quota-file mappings, on-disk dquot blocks, and in-core dquot logical inconsistencies, then triggers quotacheck when counters may still need recomputation.
- Important symbols: `xrep_quota_item_fill_bmap_hole`, `xrep_quota_item_bmap`, `xrep_quota_item`, `xrep_quota_block`, `xrep_quota_data_fork`, `xrep_quota_problems`, `xrep_quota`.
- Dependencies/integration: uses bmapi write/convert, deferred extent work, direct buffer repair of `struct xfs_dqblk`, dquot join/logging, and `xrep_force_quotacheck` when repaired counters were only capped to physical maxima rather than recomputed.
- Risks/study notes: there are two repair layers: structural block/fork repair and logical dquot-field repair. `xrep_quota_block` is intentionally verifier-oriented, rewriting entire dquot chunks if block contents are inconsistent enough to break regular dqiterate.

## `sources/bpf-next/fs/xfs/scrub/quotacheck.c`
- Purpose: implements live quotacheck by scanning every inode, accumulating shadow quota counters, and comparing them against live dquots while tracking concurrent quota updates.
- Important symbols: `xchk_setup_quotacheck`, `xqcheck_collect_inode`, `xqcheck_collect_counts`, `xqcheck_mod_live_ino_dqtrx`, `xqcheck_apply_live_dqtrx`, `xqcheck_compare_dquot`, `xqcheck_setup_scan`, `xchk_quotacheck`.
- Dependencies/integration: uses one `xfarray` per active quota type, a `rhashtable` keyed by transaction id to shadow per-transaction dqtrx deltas, `xfs_dqtrx_hook_*` to observe both delta creation and commit, and `xchk_iscan` to ignore inodes not yet scanned.
- Risks/study notes: like nlink scrub, incomplete-dataset handling is central. The two-stage hook model is subtle: one hook records per-tx deltas for already-scanned inodes, and the second applies or discards them when the transaction outcome is known.

## `sources/bpf-next/fs/xfs/scrub/quotacheck.h`
- Purpose: defines the shadow dquot counter format and control object for live quotacheck.
- Important symbols: `struct xqcheck_dquot`, flags `XQCHECK_DQUOT_WRITTEN`, `COMPARE_SCANNED`, `REPAIR_SCANNED`, `struct xqcheck`, and `xqcheck_counters_for`.
- Dependencies/integration: shared between quotacheck scrub and repair; `struct xqcheck` packages per-type sparse arrays, a mutex, inode-scan context, quota hooks, and the transaction-shadow hash table.
- Risks/study notes: sparse arrays plus flags again prevent treating absent records as initialized observations. The per-type array lookup helper is used everywhere and assumes only user/group/project dqtypes.

## `sources/bpf-next/fs/xfs/scrub/quotacheck_repair.c`
- Purpose: writes shadow quotacheck results back into live dquots and manages the superblock CHKD flags so mount-time quotacheck remains a recovery fallback if repair is interrupted.
- Important symbols: `xqcheck_commit_dquot`, `xqcheck_commit_dqtype`, `xqcheck_chkd_flags`, `xrep_quotacheck`.
- Dependencies/integration: allocates fresh transactions per dquot, joins/logs dquots, may create missing dquots with `xfs_qm_dqget(..., true, ...)`, and clears then restores `XFS_{U,G,P}QUOTA_CHKD` around the repair window.
- Risks/study notes: the deliberate clear-then-repair-then-set CHKD sequence is crash-safety logic, not just bookkeeping. Counter updates also adjust `reserved` fields alongside `count`, which matters because quota accounting stores both.

## `sources/bpf-next/fs/xfs/scrub/rcbag.c`
- Purpose: provides a multiset-like “refcount bag” of rmap extents, backed by an in-memory btree and used to track overlap/refcount state.
- Important symbols: `rcbag_init`, `rcbag_add`, `rcbag_next_edge`, `rcbag_remove_ending_at`, `rcbag_count`, `rcbag_dump`; internal `nr_items` counts total inserted items, not unique keys.
- Dependencies/integration: uses `rcbagbt_*` cursor helpers over `xfbtree`, committing or canceling xfbtree transaction state alongside the caller’s XFS transaction.
- Risks/study notes: key identity is `(startblock, blockcount)` only; repeated identical rmaps increment `rbg_refcount` instead of inserting duplicates. `rcbag_next_edge` and `remove_ending_at` assume bag state is internally ordered and consistent; unexpected missing records escalate to `-EFSCORRUPTED`.

## `sources/bpf-next/fs/xfs/scrub/rcbag.h`
- Purpose: public interface for the refcount-bag utility.
- Important symbols: lifecycle (`rcbag_init`, `rcbag_free`), mutation (`rcbag_add`, `rcbag_remove_ending_at`), query (`rcbag_count`, `rcbag_next_edge`), and debug (`rcbag_dump`).
- Dependencies/integration: intentionally opaque `struct rcbag`; callers only see XFS transaction and rmap-facing APIs.
- Risks/study notes: interface implies transactional use; most mutators require a live `struct xfs_trans *`.

## `sources/bpf-next/fs/xfs/scrub/rcbag_btree.c`
- Purpose: implements the in-memory btree backing `rcbag`, including cursor allocation, key/record ordering, verification, sizing, and CRUD wrappers.
- Important symbols: `rcbagbt_mem_cursor`, `rcbagbt_mem_init`, `rcbagbt_lookup_eq`, `get_rec`, `update`, `insert`, plus the `xfs_btree_ops`/`xfs_buf_ops` tables and cache init/destroy functions.
- Dependencies/integration: built on generic XFS mem-btree infrastructure (`xfbtree`, `xfs_btree_mem`, `xfs_btree_alloc_cursor`) with a custom magic (`RCBAG_MAGIC`) and CRC-less in-memory verifier path.
- Risks/study notes: ordering compares only `startblock` then `blockcount`; `refcount` is payload, not part of the key. Cursor cache sizing depends on `rcbagbt_maxlevels_possible`, so incorrect max-level math would affect memory layout correctness.

## `sources/bpf-next/fs/xfs/scrub/rcbag_btree.h`
- Purpose: declares on-disk/in-memory layout helpers and API for the refcount-bag btree.
- Important symbols: `RCBAG_MAGIC`, `struct rcbag_key`, `struct rcbag_rec`, address macros (`RCBAG_REC_ADDR`, etc.), sizing helpers, cursor APIs, and lookup/update/insert wrappers.
- Dependencies/integration: gated by `CONFIG_XFS_BTREE_IN_MEM`; otherwise only cache init/destroy stubs remain.
- Risks/study notes: comments explicitly note some layout macros are used by userspace, so these definitions are ABI-relevant even if kernel call sites look sparse.

## `sources/bpf-next/fs/xfs/scrub/readdir.c`
- Purpose: shared directory traversal and lookup helpers for scrub/repair, handling all XFS directory formats plus lock-acquisition support for parent-pointer validation.
- Important symbols: `xchk_dir_walk_sf`, `xchk_dir_walk_block`, `xchk_dir_walk_leaf`, `xchk_dir_walk`, `xchk_dir_lookup`, `xchk_dir_trylock_for_pptrs`.
- Dependencies/integration: wraps XFS dir format readers (`xfs_dir3_block_read`, `xfs_dir3_data_read`, `xfs_dir_lookup_args`, `xfs_dir2_format`) and is used heavily by nlink, parent, and repair code. `xchk_dir_trylock_for_pptrs` coordinates dual-inode trylocking for link cross-checks under scrub transaction constraints.
- Risks/study notes: callers must already hold directory ILOCK for walk/lookup. The tempfile-owner special case in `xchk_dir_lookup` is easy to miss: temporary directories are written with `sc->ip` as owner, so lookup owner must be overridden.

## `sources/bpf-next/fs/xfs/scrub/readdir.h`
- Purpose: declares the directory-iteration callback type and exported helpers.
- Important symbols: `typedef xchk_dirent_fn`, `xchk_dir_walk`, `xchk_dir_lookup`, `xchk_dir_trylock_for_pptrs`.
- Dependencies/integration: this is the narrow API surface that many scrubbers consume instead of talking directly to XFS dir code.
- Risks/study notes: callback receives raw `xfs_name`, filetype, and dataptr, so callers are responsible for name validation and semantic interpretation.

## `sources/bpf-next/fs/xfs/scrub/reap.c`
- Purpose: disposes of old metadata blocks after repair, carefully distinguishing crosslinked blocks from singly owned ones and combining buffer invalidation with deferred rmap/refcount/free operations.
- Important symbols: `xrep_reap_agblocks`, `xrep_reap_fsblocks`, `xrep_reap_rtblocks`, `xrep_reap_ifork`, plus a large set of internal helpers for selection, buffer invalidation, defer/roll thresholds, and AG/rtgroup-specific reap loops.
- Dependencies/integration: deeply tied to XFS rmap/refcount/free-space machinery, deferred intents (`EFI`, `RUI`, `CUI`, `BUI` families), per-AG/per-rtgroup locks, bitmap walkers, and buffer-cache scans to invalidate stale metadata buffers before frees.
- Risks/study notes: this is crash-consistency-sensitive code. It explicitly budgets transaction log reservation between deferred intents and buffer invalidations, and many comments describe which exact metadata sequence is safe for crosslinked vs non-crosslinked extents. The file/fork reap path is especially subtle because buffer aliasing is imperfectly detectable.

## `sources/bpf-next/fs/xfs/scrub/reap.h`
- Purpose: exposes block-reaping APIs and buffer-scan helpers for repair code.
- Important symbols: `xrep_reap_agblocks`, `xrep_reap_fsblocks`, `xrep_reap_ifork`, `xrep_reap_metadir_fsblocks`, optional `xrep_reap_rtblocks`, and `struct xrep_bufscan` with `xrep_bufscan_max_sectors` / `xrep_bufscan_advance`.
- Dependencies/integration: abstracts over AG, fsblock, realtime, and inode-fork cleanup paths while leaving ownership and bitmap construction to callers.
- Risks/study notes: the header documents that `xrep_reap_ifork` must not be used for arbitrary ondisk fork cleanup without satisfying its lock/state assumptions; realtime support is feature-gated with an `-EOPNOTSUPP` stub.
