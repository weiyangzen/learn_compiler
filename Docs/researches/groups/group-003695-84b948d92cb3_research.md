## `sources/bpf-next/fs/xfs/scrub/findparent.c`
- Purpose: implements live-safe parent discovery for XFS directory repair/scrub. It scans directories for child dirents pointing at `sc->ip`, with shortcuts for self-root cases and dcache hints.
- Important symbols: `struct xrep_findparent_info`, `xrep_findparent_dirent`, `xrep_findparent_walk_directory`, `__xrep_findparent_scan_start`, `xrep_findparent_scan`, `xrep_findparent_confirm`, `xrep_findparent_self_reference`, `xrep_findparent_from_dcache`. The `parent_tentative` flag tracks parent observations inferred from live dotdot changes instead of direct scan evidence.
- Dependencies/integration: tightly coupled to `xchk_iscan` live inode scanning, directory walking via `xchk_dir_walk`, dirent notifier hooks via `xfs_dir_hook_*`, inode health gates via `xfs_inode_has_sickness`, and scrub termination/error plumbing. It is used by repair paths that must release `sc->ip`’s ILOCK during global scans and then reconcile live changes.
- Risks/study notes: correctness depends on lock discipline and live-update coverage. Known failure/abort paths include sick directories, “zapped” directories, metadata-vs-regular tree mismatch, duplicate parent detection, and transient `-EBUSY`. Confirm logic intentionally special-cases root, metadir root, and unlinked dirs.

## `sources/bpf-next/fs/xfs/scrub/findparent.h`
- Purpose: public interface for parent-finding scans and confirmation helpers.
- Important symbols: `struct xrep_parent_scan_info` packages scrub context, `xchk_iscan`, dirent hook, mutex-protected `parent_ino`, and `lookup_parent`; `xrep_findparent_scan_found` is the synchronization point for live updates.
- Dependencies/integration: consumed by `findparent.c` and likely repair code needing a long-running live scan plus notifier hook.
- Risks/study notes: `parent_ino` updates are mutex protected, but callers still need the surrounding inode lock protocol described in the implementation comments to read/use results safely.

## `sources/bpf-next/fs/xfs/scrub/fsb_bitmap.h`
- Purpose: thin type-safe wrapper around `xbitmap64` for `xfs_fsblock_t` ranges.
- Important symbols: `struct xfsb_bitmap`, `xfsb_bitmap_init`, `destroy`, `set`, `walk`.
- Dependencies/integration: delegates all storage and traversal behavior to generic `xbitmap64`; useful in scrub/repair code that wants compile-time distinction between fsblocks and plain `u64`.
- Risks/study notes: no local validation beyond wrapper typing; semantics and failure modes are inherited entirely from `xbitmap64`.

## `sources/bpf-next/fs/xfs/scrub/fscounters.c`
- Purpose: scrubs global filesystem summary counters by computing expected values from in-core per-AG / realtime state and comparing them against percpu counters, optionally under freeze.
- Important symbols/config: `XCHK_FSCOUNT_MIN_VARIANCE`, warmup path `xchk_fscount_warmup`, freeze helpers `xchk_fscounters_freeze` / cleanup, aggregation `xchk_fscount_aggregate_agcounts`, realtime counting behind `CONFIG_XFS_RT`, and comparator `xchk_fscount_within_range`.
- Dependencies/integration: depends on per-AG initialization (`xfs_perag_*`), AG header reads, btree counting for pre-`lazysbcount`, realtime bitmap queries, percpu counters, and scrub state flags such as `XCHK_TRY_HARDER`, `XFS_SCRUB_IFLAG_REPAIR`, `INCOMPLETE`, `CORRUPT`. Setup may enable `XCHK_FSGATES_DRAIN` and can freeze/thaw the superblock.
- Risks/study notes: this code explicitly tolerates racing updates unless the fs is frozen; `-EDEADLOCK` signals “try again under stronger stabilization”. Negative counter readings are treated differently depending on freeze state. The aggregation path must mark scrub incomplete on partial failures to prevent repair from acting on incomplete totals.

## `sources/bpf-next/fs/xfs/scrub/fscounters.h`
- Purpose: shared state container for filesystem counter scrub/repair.
- Important symbols: `struct xchk_fscounters` stores expected totals (`icount`, `ifree`, `fdblocks`, `frextents`), delayed rt reservations, legal inode-count bounds, and `frozen` state.
- Dependencies/integration: allocated into `sc->buf` by `xchk_setup_fscounters`, then reused by scrub and repair.
- Risks/study notes: the struct assumes a two-phase workflow: setup populates bounds/state, scrub computes expected counts, repair consumes them.

## `sources/bpf-next/fs/xfs/scrub/fscounters_repair.c`
- Purpose: repairs filesystem summary counters by overwriting in-core counters with scrub-computed values while the filesystem is frozen.
- Important symbols: `xrep_fscounters` only exports one repair entry point; it updates `m_icount`, `m_ifree`, `XC_FREE_BLOCKS`, and realtime free counters with special handling for rtgroups / zoned filesystems.
- Dependencies/integration: consumes `struct xchk_fscounters` from scrub setup; relies on freeze having already been taken by setup logic.
- Risks/study notes: repair is intentionally strict about `fsc->frozen`; without freeze it treats the state as corruption. `sb_frextents` is directly updated only in the non-rtgroup case.

## `sources/bpf-next/fs/xfs/scrub/health.c`
- Purpose: maps scrub results to XFS in-core health state, including setting/clearing sickness flags after scrub or repair.
- Important symbols/config: `enum xchk_health_group`, static `type_to_health_flag[]` mapping from `XFS_SCRUB_TYPE_*` to `XFS_SICK_*`, `xchk_update_health`, `xchk_mark_healthy_if_clean`, `xchk_file_looks_zapped`, `xchk_ag_btree_del_cursor_if_sick`, `xchk_health_record`.
- Dependencies/integration: central bridge between scrub state bits (`CORRUPT`, `XCORRUPT`, repair flags) and health APIs like `xfs_inode_mark_corrupt`, `xfs_group_mark_healthy`, `xfs_fs_mark_healthy`. Also coordinates with repair via `sc->sick_mask` and `sc->healthy_mask`.
- Risks/study notes: repair paths that rebuild multiple structures must update `sc->sick_mask` correctly or health clearing/setting will be incomplete. `xchk_ag_btree_del_cursor_if_sick` deliberately skips cross-reference cursors when health already says they are unusable.

## `sources/bpf-next/fs/xfs/scrub/health.h`
- Purpose: exports health-mask lookup, scrub result propagation, cursor dropping, and “looks zapped” helpers.
- Important symbols: `xchk_health_mask_for_scrub_type`, `xchk_update_health`, `xchk_ag_btree_del_cursor_if_sick`, `xchk_mark_healthy_if_clean`, `xchk_file_looks_zapped`, `xchk_health_record`.
- Dependencies/integration: lightweight API surface for the rest of scrub.
- Risks/study notes: semantics are subtle because some helpers are only meaningful after scrub flags have been set.

## `sources/bpf-next/fs/xfs/scrub/ialloc.c`
- Purpose: scrubs inode allocation btrees (`inobt` and `finobt`), validating record structure, alignment, free/hole masks, corresponding on-disk inode clusters, and cross-references against rmap and the sibling inode tree.
- Important symbols: `struct xchk_iallocbt`, xref helpers `xchk_inobt_xref_finobt` / `xchk_finobt_xref_inobt`, cluster validators `xchk_iallocbt_check_cluster*`, alignment checker `xchk_iallocbt_rec_alignment`, record walker `xchk_iallocbt_rec`, and whole-tree entry point `xchk_iallocbt`.
- Dependencies/integration: uses generic scrub btree walker, inobt lookup/rec decoders, inode cluster buffer mapping, `xchk_inode_is_allocated`, rmap cross-reference helpers, and AG cursor setup from scrub state. Setup may enable drain when intent activity must quiesce.
- Risks/study notes: large-block geometries where one cluster spans multiple inobt records are a major complexity; the `next_startino` / `next_cluster_ino` state machine enforces sequencing. The code intentionally returns `-EDEADLOCK` in some ambiguous cache-vs-disk free-mask cases unless `TRY_HARDER` is set.

## `sources/bpf-next/fs/xfs/scrub/ialloc_repair.c`
- Purpose: rebuilds both inode allocation btrees from rmap ownership (`OWN_INODES` and `OWN_INOBT`) and installs new staged trees in the AGI.
- Important symbols: `struct xrep_ibt`, reconstruction pipeline `xrep_ibt_find_inodes`, `xrep_ibt_cluster_record`, `xrep_ibt_process_cluster`, overlap check, staging/build path `xrep_ibt_build_new_trees`, old-tree reap `xrep_ibt_remove_old_trees`, entry points `xrep_iallocbt` and `xrep_revalidate_iallocbt`.
- Dependencies/integration: depends on rmapbt being present, `xfarray` for reconstructed records, `xagb_bitmap` for old btree blocks, `xrep_newbt` for staged tree allocation, and AGI/AGF transaction helpers. Repair sets `sc->sick_mask` to both `INOBT` and `FINOBT`.
- Risks/study notes: repair assumes rmap ownership is trustworthy enough to regenerate trees. It intentionally rebuilds both trees together to avoid ambiguous ownership splits. Revalidation temporarily mutates `sc->sm->sm_type`, so callers must preserve/restore it exactly as done here.

## `sources/bpf-next/fs/xfs/scrub/ino_bitmap.h`
- Purpose: type-safe inode-number bitmap wrapper over `xbitmap64`.
- Important symbols: `struct xino_bitmap`, `xino_bitmap_init`, `destroy`, `set`, `test`.
- Dependencies/integration: intended for scrub code tracking individual `xfs_ino_t` values rather than block ranges.
- Risks/study notes: only single-inode granularity is exposed here; no local walk API.

## `sources/bpf-next/fs/xfs/scrub/inode.c`
- Purpose: inode scrub setup plus core inode validation and cross-reference checks.
- Important symbols: setup path `xchk_setup_inode`, handle install helper `xchk_install_handle_iscrub`, dinode field validators (`xchk_inode_extsize`, `xchk_inode_cowextsize`, `xchk_inode_flags`, `xchk_inode_flags2`, `xchk_dinode`), cross-reference helpers (`xchk_inode_xref_finobt`, `_bmap`, `_xref`), and entry point `xchk_inode`.
- Dependencies/integration: combines safe/untrusted iget paths, fallback direct inobt/imap reasoning when iget fails, AGI locking for unstable cases, reflink/shared-extent checks, unlinked-list consistency, and rmap/finobt/bmap cross-reference helpers.
- Risks/study notes: setup distinguishes “inode truly absent/free” from “inode allocated but too corrupt to iget”. Many validations are advisory (`warning`, `preen`) rather than hard corruption. Metadir restrictions are enforced during scrub-by-handle to avoid deadlock-prone scan recursion.

## `sources/bpf-next/fs/xfs/scrub/inode_repair.c`
- Purpose: repairs inode records, first by making the raw on-disk dinode pass verifiers, then by fixing live in-core inconsistencies and reconnecting bookkeeping such as the unlinked list.
- Important symbols: `struct xrep_inode`, setup `xrep_setup_inode`, raw-buffer repair flow `xrep_dinode_*` family, mode recovery via full-directory scan `xrep_dinode_find_mode`, rmap-based fork/block counting, fork zapping/reset helpers, live inode fixes (`xrep_inode_blockcounts`, `_ids`, `_timestamps`, `_flags`, `_pptr`, `_unlinked`), and top-level `xrep_inode`.
- Dependencies/integration: uses rmap scans across all AGs and rtgroups, directory walking for ftype inference, inode cluster buffer surgery, quota recheck forcing, attr-fork creation for parent pointers, reflink flag clearing, and defer completion.
- Risks/study notes: this file makes explicit policy choices with security/usability impact: bad mode becomes a root-owned regular file fallback; zapped attr/data forks can discard ACLs or mappings pending later specialized repair; directory/symlink salvage may reduce contents to minimal placeholders. `-EBUSY` during mode discovery is treated as a partial, retryable condition.

## `sources/bpf-next/fs/xfs/scrub/iscan.c`
- Purpose: live inode scanner that walks all allocated inodes while remaining correct under concurrent inode creation/deletion by combining AGI-held cursor advancement with live-update predicates.
- Important symbols: scan cursor machinery `xchk_iscan_find_next`, `xchk_iscan_move_cursor`, `xchk_iscan_advance`, batch iget path `xchk_iscan_iget`, batch bookkeeping `__batch_ino` / `__skipped_inomask`, public iteration API `xchk_iscan_iter`, and live-update selector `xchk_iscan_want_live_update`.
- Dependencies/integration: depends on inobt lookups under AGI, passive perag references, killable waits, inodegc flush/push, and caller-provided live-update hooks. `skip_ino` support lets callers suppress a specific inode from scans.
- Risks/study notes: correctness depends on callers marking visited inodes only after taking exclusive-enough locks. `-EAGAIN`, `-EBUSY`, and `-ECANCELED` have distinct meanings. The wraparound math around `scan_start_ino` / `__visited_ino` is central to deciding whether hooks must replay updates.

## `sources/bpf-next/fs/xfs/scrub/iscan.h`
- Purpose: exposes live inode scan state and API.
- Important symbols/config: `struct xchk_iscan` fields for scan start, current cursor, visited cursor, retry timing, batch inode cache, `XCHK_ISCAN_OPSTATE_ABORTED`, `XCHK_ISCAN_OPSTATE_TRYLOCK_AGI`, and helper setters/testers.
- Dependencies/integration: shared by parent-finding, inode-mode recovery, and any scrub/repair feature needing filesystem-wide inode scans with live updates.
- Risks/study notes: the header exposes internal-looking fields because implementation and hook users coordinate via shared state; misuse outside the intended protocol could break update coverage.

## `sources/bpf-next/fs/xfs/scrub/listxattr.c`
- Purpose: generic iterator over all xattrs in an inode, supporting shortform, leaf, and node-format attr structures.
- Important symbols: format walkers `xchk_xattr_walk_sf`, `xchk_xattr_walk_leaf_entries`, `xchk_xattr_walk_leaf`, dabtree traversal helpers `xchk_xattr_find_leftmost_leaf`, `xchk_xattr_walk_node`, and public entry `xchk_xattr_walk`.
- Dependencies/integration: relies on attr fork layout helpers, attr leaf/node readers, `xdab_bitmap` loop detection, and the caller-supplied callbacks `xchk_xattr_fn` / `xchk_xattrleaf_fn`.
- Risks/study notes: node-format traversal explicitly detects revisits/loops and treats them as `-EFSCORRUPTED`. Callers must already hold the inode ILOCK and cannot expect restartable cursor semantics.

## `sources/bpf-next/fs/xfs/scrub/listxattr.h`
- Purpose: callback typedefs and public xattr-walk API.
- Important symbols: `xchk_xattr_fn`, `xchk_xattrleaf_fn`, `xchk_xattr_walk`.
- Dependencies/integration: used by scrub modules needing read-only enumeration of attr names/values.
- Risks/study notes: callback contract differs for local vs remote attrs because remote entries pass `value = NULL` and only length metadata.

## `sources/bpf-next/fs/xfs/scrub/metapath.c`
- Purpose: scrubs and optionally repairs metadata-directory-tree paths so that well-known metadata files are reachable at the expected metadir path and point to the expected inode.
- Important symbols/config: `struct xchk_metapath`, setup dispatch `xchk_setup_metapath` with `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA` specializations, validation path `xchk_metapath`, and repair helpers `xrep_metapath_try_link` / `_try_unlink` / `_link` / `_unlink` under `CONFIG_XFS_ONLINE_REPAIR`.
- Dependencies/integration: integrates metadir inode pointers from mount/quota/rtgroup state, directory lookup and child add/remove helpers, parent pointers when enabled, per-operation space reservations, inode locking, and transaction rolling.
- Risks/study notes: repair is deliberately last-stage because it needs to create directory structure, own transactions, and take ILOCKs freely. The unlink path must handle stale or bogus child inode numbers and optionally remove parent pointers in tandem.

## `sources/bpf-next/fs/xfs/scrub/newbt.c`
- Purpose: shared staging/allocation engine for building replacement btrees during repair, including block reservation, bulk-load slack tuning, autoreap handling, and final cleanup.
- Important symbols: slack heuristic `xrep_newbt_estimate_slack`, initializers `xrep_newbt_init_ag` / `_inode` / `_metadir_inode` / `_bare`, reservation tracking `struct xrep_newbt_resv`, block allocation paths for AG/file repairs, reclaim path `xrep_newbt_free`, public commit/cancel APIs, and `xrep_newbt_claim_block` for bload callbacks.
- Dependencies/integration: built around `xfs_btree_bload`, allocation APIs, deferred frees/EFIs, per-AG reservations, fake-root staging structures, and scrub transaction lifecycle.
- Risks/study notes: allocation strategy changes when free space drops below 10%, preferring tightly packed btrees. Cleanup behavior differs depending on whether the new tree was committed. The code assumes repairs reserved the correct number of blocks, so large unused remainders are unexpected.

## `sources/bpf-next/fs/xfs/scrub/newbt.h`
- Purpose: declarations and state structures for staged btree rebuild support.
- Important symbols: `struct xrep_newbt_resv`, `struct xrep_newbt`, initializer APIs, `xrep_newbt_alloc_blocks`, `xrep_newbt_add_extent`, `commit`, `cancel`, `claim_block`, `xrep_newbt_unused_blocks`.
- Dependencies/integration: consumed by repair modules such as inode-btree rebuilds and any future staged btree replacement logic.
- Risks/study notes: `xrep_newbt` combines both allocation policy and staging-root storage; callers must pick the correct initializer based on AG-vs-inode-vs-metadir ownership semantics.
