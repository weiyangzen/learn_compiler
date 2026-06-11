## `sources/bpf-next/fs/ext4/mballoc.c`
Purpose: ext4’s multiblock allocator implementation. It manages allocation, preallocation, free-space accounting, buddy-cache initialization, discard/TRIM, and debug/stat reporting. The file is the allocator’s execution core, not just helpers.

Important symbols/configuration:
- Slab caches: `ext4_pspace_cachep`, `ext4_ac_cachep`, `ext4_free_data_cachep`, plus `ext4_groupinfo_caches[]` for per-group metadata sizing by block size.
- Core state machines:
  - `ext4_allocation_context` drives one allocation request.
  - Criteria progression: `CR_POWER2_ALIGNED` -> `CR_GOAL_LEN_FAST` -> `CR_BEST_AVAIL_LEN` -> `CR_GOAL_LEN_SLOW` -> `CR_ANY_FREE`.
  - `ac_status` transitions through `AC_STATUS_CONTINUE/FOUND/BREAK`.
- Buddy/bitmap primitives: `mb_test_bit`, `mb_set_bit`, `mb_find_next_zero_bit`, `mb_find_buddy`, `mb_mark_used`, `mb_free_blocks`, `mb_find_extent`.
- Optimized scan indices: per-order xarrays `s_mb_largest_free_orders[]` and `s_mb_avg_fragment_size[]`, maintained by `mb_set_largest_free_order()` and `mb_update_avg_fragment_size()`.
- Tunables/defaults consumed here: `s_mb_min_to_scan`, `s_mb_max_to_scan`, `s_mb_order2_reqs`, `s_mb_group_prealloc`, `s_mb_stream_request`, `s_mb_max_linear_groups`, `s_mb_best_avail_max_trim_order`, `s_mb_prefetch`, `s_mb_prefetch_limit`.
- Debug/test gates:
  - `DOUBLE_CHECK` mirrors bitmap state for corruption detection.
  - `AGGRESSIVE_CHECK` validates buddy invariants in `__mb_check_buddy()`.
  - KUnit exports expose internals such as `mb_mark_used_test`, `ext4_mb_load_buddy_test`, `ext4_mb_mark_context`.

Dependencies:
- Heavy coupling to ext4 internals from `ext4.h`, `ext4_jbd2.h`, journal handles, quota, flex_bg, cluster conversions, inode/group helpers, tracepoints, xarray, folios, per-cpu counters, workqueues.
- Uses block bitmaps from disk and a synthetic in-memory buddy cache inode (`s_buddy_cache`).

Integration role:
- Main entrypoint is `ext4_mb_new_blocks()`: quota/free-cluster reservation -> optional PA reuse -> request normalization -> group scan/buddy allocation -> on-disk bitmap update via `ext4_mb_mark_diskspace_used()` -> PA lifecycle/accounting.
- Freeing path: `ext4_free_blocks()` / `ext4_mb_clear_bb()` update disk bitmap, defer reuse when needed through `ext4_free_data` trees/lists, later committed by `ext4_process_freed_data()`.
- Mount lifecycle: `ext4_mb_init()` builds allocator state and caches; `ext4_mb_release()` tears it down.
- Maintenance paths: prefetch (`ext4_mb_prefetch*`), discard/TRIM (`ext4_discard_work`, `ext4_trim_fs`), preallocation discard, `/proc`/seq statistics.

Risks:
- Very concurrency-sensitive: correctness depends on group lock, PA locks, inode PA tree locks, locality-group mutexes, folio references, and RCU list removal ordering.
- Buddy/on-disk/PA consistency is manually maintained; corruption paths often mark group bitmap corrupt and continue with degraded trust.
- Allocation policy mutates request size (`CR_BEST_AVAIL_LEN`, normalization), so callers must tolerate shorter or repositioned allocations.
- Fast-commit replay has special simplified allocation/free logic; divergence from normal path is a correctness hotspot.
- Many retry/fallback paths hide partial failure; study `ext4_mb_discard_allocated_blocks()`, `ext4_mb_try_best_found()`, and `ext4_mb_discard_preallocations_should_retry()` closely.

Study notes:
- Read in this order: `ext4_mb_initialize_context()` -> `ext4_mb_use_preallocated()` -> `ext4_mb_normalize_request()` -> `ext4_mb_regular_allocator()` -> `ext4_mb_mark_diskspace_used()` -> `ext4_mb_release_context()`.
- For free-space structure understanding, pair `ext4_mb_generate_buddy()`, `mb_mark_used()`, and `mb_free_blocks()`.
- For scan optimization, compare `ext4_mb_scan_groups_linear()` vs the xarray-based `*_p2_aligned`, `*_goal_fast`, `*_best_avail`.
- The long top-of-file comments are operational design notes, not stale boilerplate; they explain the intended invariants and lock ordering.

## `sources/bpf-next/fs/ext4/mballoc.h`
Purpose: public/private interface and core data structures for ext4 multiblock allocation. It defines allocator defaults, request/PA/free-extent representations, locality-group state, and exported helpers.

Important symbols/configuration:
- Defaults: `MB_DEFAULT_MAX_TO_SCAN`, `MB_DEFAULT_MIN_TO_SCAN`, `MB_DEFAULT_STREAM_THRESHOLD`, `MB_DEFAULT_ORDER2_REQS`, `MB_DEFAULT_GROUP_PREALLOC`, `MB_DEFAULT_LINEAR_LIMIT`, `MB_DEFAULT_LINEAR_SCAN_THRESHOLD`, `MB_DEFAULT_BEST_AVAIL_TRIM_ORDER`.
- `MB_NUM_ORDERS(sb)` defines buddy depth from block size.
- Key structs:
  - `ext4_free_data`: deferred-frees tracked in both sb list and group RB tree.
  - `ext4_prealloc_space`: inode or locality-group PA, with dual membership (`inode_node` or `lg_list`) and group list linkage.
  - `ext4_free_extent`: logical/group/start/len tuple in cluster units.
  - `ext4_locality_group`: per-CPU PA buckets guarded by `lg_mutex` and `lg_prealloc_lock`.
  - `ext4_allocation_context`: full allocator working set, including original/goal/best/final extents, scan counters, folio pins, chosen PA, and LG binding.
  - `ext4_buddy`: live view of one group’s bitmap/buddy folios and metadata.
- Inline helpers:
  - `ext4_grp_offs_to_block()` converts group-relative allocation results to fs block numbers.
  - `extent_logical_end()` and `pa_logical_end()` avoid overflow by using `loff_t`.

Dependencies:
- Pulls in ext4 core headers plus quota, buffer_head, block layer, proc/seq, folio/page cache, mutex, journal definitions.
- The header assumes types and enums from `ext4.h` such as `EXT4_MB_NUM_CRS`, cluster conversion macros, and `ext4_group_info`.

Integration role:
- Serves as the structural contract between `mballoc.c` and the rest of ext4.
- Declares `ext4_mballoc_query_range()` and `ext4_mb_mark_context()`, plus KUnit-visible test entrypoints when enabled.
- Encodes the allocator’s cluster-based abstraction boundary; much of `mballoc.c` operates in clusters, with conversions centralized through macros/helpers.

Risks:
- `ext4_prealloc_space` is overloaded for two ownership models; misuse of the unioned node/lock fields would corrupt either inode RB trees or LG lists.
- `ext4_allocation_context` is stateful and partially self-mutating; fields like `ac_g_ex`, `ac_b_ex`, `ac_f_ex`, and `ac_orig_goal_len` have distinct meanings that are easy to conflate.
- Unit conventions matter: several fields are cluster-based while logical offsets are block-based.

Study notes:
- Use this header as the map for reading `mballoc.c`; nearly every major algorithm manipulates `ext4_allocation_context`, `ext4_prealloc_space`, or `ext4_buddy`.
- The comments on locality groups and PA hash sizing explain why `PREALLOC_TB_SIZE` is order-bucketed rather than size-exact.

## `sources/bpf-next/fs/ext4/migrate.c`
Purpose: block-mapping format migration for ext4 inodes. It converts classic indirect block mappings to extents (`ext4_ext_migrate`) and supports a narrow reverse path from very simple extent trees back to `i_data[]` (`ext4_ind_migrate`).

Important symbols/configuration:
- `struct migrate_struct` tracks the currently coalesced logical/physical range while walking old mappings.
- Extent-building helpers:
  - `update_extent_range()`, `update_ind_extent_range()`, `update_dind_extent_range()`, `update_tind_extent_range()` walk direct/indirect trees and aggregate contiguous mappings.
  - `finish_range()` materializes one aggregated range into a temp inode’s extent tree via `ext4_ext_insert_extent()`.
- Cleanup helpers:
  - `free_ind_block()`, `free_dind_blocks()`, `free_tind_blocks()` free old indirect metadata after successful migration.
  - `free_ext_block()` / `free_ext_idx()` free extent index metadata on rollback.
- Swap step: `ext4_ext_swap_inode_data()` copies extent-root data from the temp inode into the real inode and frees old indirect metadata.
- Reverse conversion: `ext4_ind_migrate()` only supports depth-0, at-most-one-extent cases and rejects bigalloc.

Dependencies:
- Depends on ext4 extent APIs (`ext4_find_extent`, `ext4_ext_insert_extent`, `ext4_ext_tree_init`, `ext4_ext_check_inode`), journaling credit management, inode state/flags, and `ext4_free_blocks`.
- Uses `i_data_sem` and writeback exclusion helpers to serialize against concurrent block mapping changes.

Integration role:
- `ext4_ext_migrate()` is a transactional rewrite path: create hidden temp inode -> rebuild mapping as extents -> atomically swap inode mapping state -> free old indirect metadata -> reset temp inode for deletion.
- It explicitly disables fast commit eligibility for the transaction because the mapping rewrite is not replayed through fast commit.
- `ext4_ind_migrate()` is the inverse compatibility path for trivial files only.

Risks:
- Migration can fail with `-EAGAIN` if concurrent block allocation clears `EXT4_STATE_EXT_MIGRATE`; the code expects racing allocators to invalidate the attempt.
- Credit management is incremental; missed journal credit estimation would be dangerous, so the code repeatedly uses `ext4_journal_ensure_credits()` / `ext4_datasem_ensure_credits()`.
- Reverse migration is intentionally narrow and rejects most real extent shapes (`eh_depth != 0`, more than one extent, bigalloc, large physical block numbers).
- Temp inode checksum seed is temporarily overridden to preserve correct metadata checksum generation, then restored; that is subtle and easy to overlook.

Study notes:
- For forward migration, follow: `ext4_ext_migrate()` -> `update_*_extent_range()` -> `finish_range()` -> `ext4_ext_swap_inode_data()`.
- The migration does not rewrite file data, only metadata layout and ownership/accounting around metadata blocks.
- Watch the distinction between freeing data blocks vs freeing only mapping metadata blocks; this file mostly preserves data ownership and only re-encodes mapping.

## `sources/bpf-next/fs/ext4/mmp.c`
Purpose: ext4 MMP (multiple mount protection) implementation. It validates, writes, and periodically refreshes the dedicated MMP block so a filesystem is not safely mounted by multiple nodes at once.

Important symbols/configuration:
- Checksum helpers: `ext4_mmp_csum()`, `ext4_mmp_csum_verify()`, `ext4_mmp_csum_set()` gate integrity when `metadata_csum` is enabled.
- IO helpers:
  - `read_mmp_block()` forces a disk read of the MMP block, bypassing stale cache assumptions by clearing `uptodate`.
  - `write_mmp_block_thawed()` submits synchronous metadata-priority writes; `write_mmp_block()` wraps it with freeze protection.
- Background updater: `kmmpd()` periodically advances `mmp_seq`, updates timestamp/node/device identity, and self-checks if writes appear delayed.
- Lifecycle:
  - `ext4_multi_mount_protect()` performs startup validation, wait/re-read arbitration, writes a fresh random sequence, and starts `kmmpd`.
  - `ext4_stop_mmpd()` stops the thread and releases the retained buffer head.
- Sequence generation: `mmp_new_seq()` avoids values above `EXT4_MMP_SEQ_MAX`.

Dependencies:
- Uses ext4 checksum helpers, mount feature checks, buffer_head/block IO, kernel thread APIs, utsname, timing/jiffies, and freeze-aware superblock write guards.
- Reads MMP parameters from the on-disk superblock, notably `s_mmp_block` and `s_mmp_update_interval`.

Integration role:
- Called during mount/remount to arbitrate ownership of the filesystem before normal operation proceeds.
- `kmmpd` keeps the MMP heartbeat alive during mount lifetime and writes `EXT4_MMP_SEQ_CLEAN` on clean shutdown.
- Error/reporting paths use `dump_mmp_msg()` / `__dump_mmp_msg()` to surface prior node/device/timestamp context.

Risks:
- Failure to write or re-read the MMP block reliably leads to mount refusal or forced abort; this is intentionally conservative.
- `ext4_multi_mount_protect()` includes timed waits based on advertised intervals; large/stale `mmp_check_interval` values can slow mounts noticeably.
- Detection is based on sequence and nodename/device identity in the MMP block; correctness depends on actual device visibility and synchronous IO semantics.
- If the feature is disabled while `kmmpd` runs, the thread exits with a warning; callers must stop it cleanly.

Study notes:
- Read the startup handshake in `ext4_multi_mount_protect()` together with the steady-state loop in `kmmpd()`.
- The distinction between `write_mmp_block_thawed()` and `write_mmp_block()` matters: mount-time writes rely on `s_umount` protection instead of extra freeze guards.
- `read_mmp_block()` is intentionally stricter than ordinary buffered reads; it is verifying liveness, not just reading metadata.
