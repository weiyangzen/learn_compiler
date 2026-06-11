## `sources/bpf-next/fs/f2fs/iostat.c`

Purpose: implements F2FS runtime I/O accounting and latency tracking, exposing counters through `seq_file`, periodic tracepoints, and per-bio latency context management.

Important symbols/configuration:
- `iostat_info_seq_show()` prints cumulative byte/count/average stats for `enum iostat_type`, read-folio order counts, and “other” ops.
- `f2fs_record_iostat()` emits periodic deltas through `trace_f2fs_iostat()` and calls `__record_iostat_latency()` for latency snapshots.
- `f2fs_update_iostat()` and `f2fs_update_read_folio_count()` are the hot-path accounting entry points guarded by `sbi->iostat_enable`.
- `iostat_alloc_and_bind_ctx()`, `iostat_update_submit_ctx()`, and `iostat_update_and_unbind_ctx()` manage `bio->bi_private` wrapping so submit/completion can measure latency.
- Global allocators `bio_iostat_ctx_cache` and `bio_iostat_ctx_pool` are initialized by `f2fs_init_iostat_processing()`.
- Compression-aware accounting is conditional on `CONFIG_F2FS_FS_COMPRESSION`; the whole facility depends on declarations in `iostat.h`.

Dependencies:
- `struct f2fs_sb_info` fields such as `iostat_bytes`, `iostat_count`, `iostat_io_lat`, locks, and period state.
- Kernel timing/helpers: `jiffies`, `ktime_get_real_seconds()`, `msecs_to_jiffies()`, `jiffies_to_msecs()`.
- Tracepoints from `<trace/events/f2fs.h>`.
- BIO completion path semantics via `bio->bi_private`.

Integration role:
- Central aggregation layer for filesystem-visible and tracepoint-visible I/O metrics.
- Bridges node/data/meta I/O submission paths with completion-time latency accounting.
- Supports proc/debugfs-style reporting via `seq_file` and external observability via tracepoints.

Risks:
- `bio->bi_private` is repurposed; callers must preserve the bind/unbind protocol exactly or post-read / `sbi` pointers will be restored incorrectly.
- Periodic tracing uses lockless time checks plus locked recheck; correct but easy to misuse if copied elsewhere.
- Latency stats are reset after each trace emission, so consumers must understand they are period snapshots, not cumulative totals.
- `MAX_IOSTAT_PERIOD_MS` comment says “1 day” but value `8640000` is 2.4 hours; either comment or constant is inconsistent in visible code.

Study notes:
- Read alongside the sites that call `iostat_alloc_and_bind_ctx()` and `iostat_update_submit_ctx()` to understand BIO lifecycle coverage.
- Map `enum iostat_type` values from core F2FS headers to the printed categories here.
- Tracepoints are the main external ABI-like interface for tooling; field stability matters more than the `seq_file` formatting.

## `sources/bpf-next/fs/f2fs/iostat.h`

Purpose: public interface for the F2FS iostat subsystem, including latency type definitions, context structs, lifecycle APIs, and no-op fallbacks when iostat support is disabled.

Important symbols/configuration:
- `enum iostat_lat_type` defines latency classes: `READ_IO`, `WRITE_SYNC_IO`, `WRITE_ASYNC_IO`.
- `NUM_PREALLOC_IOSTAT_CTXS`, `DEFAULT_IOSTAT_PERIOD_MS`, `MIN_IOSTAT_PERIOD_MS`, `MAX_IOSTAT_PERIOD_MS` control pool sizing and period bounds.
- `struct iostat_lat_info` stores cumulative latency totals, peaks, and bio counts indexed by latency type and `NR_PAGE_TYPE`.
- `struct bio_iostat_ctx` is the submission/completion cookie stored in `bio->bi_private`.
- Inline helpers `iostat_update_submit_ctx()` and `get_post_read_ctx()` are part of the fast path.
- `#ifdef CONFIG_F2FS_IOSTAT` switches between real declarations and stubbed inline no-ops.

Dependencies:
- Relies on F2FS core types such as `struct f2fs_sb_info`, `enum iostat_type`, `enum page_type`, and `NR_PAGE_TYPE`.
- Uses `struct bio`, `struct folio`, `struct inode`, `struct seq_file`, and opaque `struct bio_post_read_ctx`.

Integration role:
- Header contract between I/O submission/completion code and the implementation in `iostat.c`.
- Provides compile-time elimination of the subsystem when `CONFIG_F2FS_IOSTAT` is off without forcing callsite `#ifdef`s.

Risks:
- `get_post_read_ctx()` returns different underlying meanings depending on config: wrapped context when enabled, raw `bio->bi_private` when disabled. Callers must follow the documented convention.
- `iostat_update_submit_ctx()` assumes `bio->bi_private` already contains a valid `bio_iostat_ctx`.

Study notes:
- This header is the best map of the feature boundary: initialization, update hooks, and completion hooks.
- The stub branch is important for reasoning about callsites shared across kernels/builds.

## `sources/bpf-next/fs/f2fs/namei.c`

Purpose: implements F2FS directory and pathname operations: inode creation, lookup, link/unlink, symlink, mkdir/rmdir, tmpfile, mknod, rename, whiteout, and extension-based temperature/compression policy at create time.

Important symbols/configuration:
- Extension helpers `is_extension_exist()`, `is_temperature_extension()`, `is_compress_extension()` drive filename-policy matching.
- `f2fs_update_extension_list()` mutates on-disk superblock extension lists, separating cold and hot extensions.
- `set_compress_new_inode()` decides per-new-inode compression behavior using mount options, superblock extension lists, and inherited flags.
- `set_file_temperature()` marks files hot/cold based on extension list membership.
- `f2fs_new_inode()` is the core constructor: allocates nid, initializes ownership/quota/encryption/inline features/flags/extent tree, then applies compression and temperature policies.
- VFS operation implementations include `f2fs_create`, `f2fs_lookup`, `f2fs_unlink`, `f2fs_symlink`, `f2fs_mkdir`, `f2fs_mknod`, `f2fs_tmpfile`, `f2fs_rename`, `f2fs_cross_rename`, `f2fs_rename2`.
- Final exported operation tables: `f2fs_dir_inode_operations`, `f2fs_symlink_inode_operations`, `f2fs_encrypted_symlink_inode_operations`, `f2fs_special_inode_operations`.

Dependencies:
- Broadly depends on F2FS inode/node/segment/xattr/ACL helpers, fscrypt, quota, Unicode casefolding, and tracepoints.
- Uses many internal locking/protocol helpers: `f2fs_lock_op()`, `f2fs_add_link()`, `f2fs_handle_failed_inode()`, orphan handling, project quota inheritance checks.

Integration role:
- This is the filesystem’s VFS-facing namespace layer.
- It connects user-visible path operations to nid allocation, inode instantiation, directory entry manipulation, orphan tracking, and sync semantics.
- Rename/tmpfile flows coordinate with recovery/orphan logic in other F2FS subsystems.

Risks:
- `f2fs_update_extension_list()` uses `memcpy(extlist[i], extlist[i + 1], F2FS_EXTENSION_LEN * (total_count - i - 1));`; the source/destination ranges overlap, so `memmove` would normally be safer. In-kernel `memcpy` on overlap is undefined by interface.
- Extension policy is split between superblock lists and mount-option lists; behavior depends on both and on lock coverage (`sb_lock` only around superblock list reads).
- Rename logic is intricate: project quota restrictions, inline-dir conversion, whiteout handling, orphan lifecycle, and `i_pino` maintenance all need to stay consistent for fsck/recovery.
- `f2fs_lookup()` deliberately avoids negative dentry caching for casefolded Unicode cases; behavior differs by config and VFS expectations.

Study notes:
- Start with `f2fs_new_inode()` to understand feature inheritance order: quota/project id, encryption, extra attrs, inline xattrs/dentry/data, compression, temperature.
- Then follow one simple path (`f2fs_create`) and one hard path (`f2fs_rename`) to see how namei delegates to lower-level metadata operations.

## `sources/bpf-next/fs/f2fs/node.c`

Purpose: implements F2FS node/NAT/free-nid management, node page cache I/O, dnode traversal/allocation/truncation, fsync node tracking, checkpoint flushing of NAT state, and parts of recovery support for inode/xattr/node metadata.

Important symbols/configuration:
- Slab caches: `nat_entry_slab`, `free_nid_slab`, `nat_entry_set_slab`, `fsync_node_entry_slab`.
- NAT cache and dirtying: `__alloc_nat_entry()`, `__init_nat_entry()`, `cache_nat_entry()`, `set_node_addr()`, `f2fs_flush_nat_entries()`.
- Free nid lifecycle: `add_free_nid()`, `remove_free_nid()`, `f2fs_build_free_nids()`, `f2fs_alloc_nid()`, `f2fs_alloc_nid_done()`, `f2fs_alloc_nid_failed()`.
- Node traversal/allocation: `get_node_path()`, `f2fs_get_dnode_of_data()`, `f2fs_new_node_folio()`, `f2fs_get_node_folio()`, `f2fs_ra_node_page()`.
- Truncation/removal: `truncate_node()`, `truncate_dnode()`, `truncate_nodes()`, `f2fs_truncate_inode_blocks()`, `f2fs_remove_inode_page()`.
- Writeback/fsync: `__write_node_folio()`, `f2fs_fsync_node_pages()`, `f2fs_sync_node_pages()`, `f2fs_wait_on_node_pages_writeback()`, `f2fs_node_aops`.
- Recovery helpers in this file: inline xattr/xattr node/inode page restore, node summary reconstruction.
- Memory-throttle logic: `f2fs_available_free_memory()` gates cache growth per component.

Dependencies:
- Strongly coupled to `node.h`, `segment.h`, `iostat.h`, extent caches, checkpoint state, journal/cursum management, address-space operations, and F2FS validity/error handlers.
- Uses radix trees, folios, writeback APIs, block allocator state, NAT bitmaps, and checkpoint journal_rwsem ordering.

Integration role:
- Core metadata engine for node addressing and NAT translation.
- Supplies nid allocation used by `namei.c` inode creation and by recovery paths.
- Supplies node page read/writeback hooks used by page cache and checkpoint/fsync flows.
- Maintains the bridge between logical node ids and on-disk NAT/current-segment journal state.

Risks:
- Locking is complex: `nat_tree_lock`, `nat_list_lock`, `nid_list_lock`, `build_lock`, `journal_rwsem`, `node_write`, and folio locks all interact. Many comments encode deadlock-avoidance constraints.
- `f2fs_get_node_info()` retries around `nat_tree_lock` and `journal_rwsem` contention to avoid blocking checkpoint; subtle starvation/performance behavior depends on those conditions.
- Free nid discovery merges NAT pages, free-nid bitmaps, and current journal state; stale or duplicated free nid handling is explicitly guarded but easy to regress.
- `set_node_addr()` and NAT dirty state transitions are correctness-critical for checkpoint, fsync, and recovery.
- Many error paths escalate to `SBI_NEED_FSCK`/`f2fs_handle_error()`, showing this file is a primary corruption boundary.

Study notes:
- Read in layers: first `node.h` layout helpers, then `f2fs_get_node_info()`/NAT cache, then nid allocation, then dnode traversal, then writeback.
- `f2fs_get_dnode_of_data()` is the central logical-to-physical metadata walker; many higher-level operations depend on it.
- `__write_node_folio()` is the key persistence path tying footer marks, NAT updates, fsync bookkeeping, and iostat together.

## `sources/bpf-next/fs/f2fs/node.h`

Purpose: defines node/NAT/free-nid constants, data structures, flag helpers, node footer accessors, NAT address calculations, and inline utilities shared across F2FS node-management code.

Important symbols/configuration:
- Addressing macros: `START_NID()`, `NAT_BLOCK_OFFSET()`, `current_nat_addr()`, `next_nat_addr()`.
- Cache/tuning constants: `FREE_NID_PAGES`, `MAX_FREE_NIDS`, `MAX_RA_NODE`, `DEF_RAM_THRESHOLD`, `DEF_DIRTY_NAT_RATIO_THRESHOLD`, `DEF_NAT_CACHE_THRESHOLD`, `DEF_RF_NODE_BLOCKS`, `NAT_VEC_SIZE`.
- `struct node_info`, `struct nat_entry`, `struct nat_entry_set`, `struct free_nid`.
- NAT flags enum: `IS_CHECKPOINTED`, `HAS_FSYNCED_INODE`, `HAS_LAST_FSYNC`, `IS_DIRTY`, `IS_PREALLOC`.
- Footer accessors and mutators: `ino_of_node()`, `nid_of_node()`, `ofs_of_node()`, `cpver_of_node()`, `next_blkaddr_of_node()`, `fill_node_footer()`, `fill_node_footer_blkaddr()`, `copy_node_footer()`.
- Node-type helpers: `IS_DNODE()`, `set_nid()`, `get_nid()`, `is_cold_node()`, `is_fsync_dnode()`, `is_dent_dnode()`, `set_dentry_mark()`, `set_fsync_mark()`.

Dependencies:
- Requires F2FS on-disk structures such as `struct f2fs_node`, `struct f2fs_nat_entry`, checkpoint bits, and many core macros from `f2fs.h`.
- Some helpers depend on `CONFIG_F2FS_CHECK_FS` for bitmap mirroring and inode checksum updates.

Integration role:
- Shared ABI-like internal contract for all node/NAT code.
- Encodes the logical node tree layout used by traversal, truncation, recovery, and fsck-compatible footer interpretation.

Risks:
- `IS_DNODE()` and node offset numbering encode filesystem layout assumptions; any mismatch with on-disk format would corrupt traversal/recovery.
- `fill_node_footer()` preserves some old flag bits while rewriting offset/nid/ino; callers must choose `reset` correctly.
- `set_nid()` waits for writeback and dirties the folio; it is not a trivial setter.

Study notes:
- This header is the quickest way to understand F2FS’s inode/direct/indirect/double-indirect node numbering scheme.
- The footer flag bits are central to recovery (`FSYNC`, `DENT`, coldness) and to writeback behavior.

## `sources/bpf-next/fs/f2fs/recovery.c`

Purpose: implements roll-forward recovery for fsynced F2FS metadata/data after checkpoint boundaries, including scanning recoverable node chains, reconstructing missing inodes/dentries, replaying data block mappings, and final checkpointing.

Important symbols/configuration:
- `f2fs_space_for_roll_forward()` bounds recovery by free blocks and `max_rf_node_blocks`.
- `find_fsync_dnodes()` scans the warm-node current segment following `next_blkaddr_of_node()` to discover fsynced dnodes/inodes.
- `sanity_check_node_chain()` uses Floyd cycle detection to detect looped recovery chains.
- `recover_inode()`, `recover_dentry()`, `recover_quota_data()`, `recover_inline_flags()` restore inode metadata and namespace state from recovered node pages.
- `do_recover_data()` replays inline xattr/data and data block addresses into live dnodes, including conflict resolution via `check_index_in_prev_nodes()`.
- `recover_data()` performs the full scan/replay pass and then allocates fresh segments.
- `f2fs_recover_fsync_data()` is the top-level orchestration: prevent checkpoint, find fsynced nodes, optionally recover, clean caches, fix write pointers, and write a recovery checkpoint.

Dependencies:
- Depends heavily on `node.c` APIs (`f2fs_get_dnode_of_data()`, `f2fs_recover_inode_page()`, `f2fs_recover_inline_xattr()`, `f2fs_replace_block()`, etc.), segment summaries, quota, encryption/casefold naming, and checkpoint control.
- Uses warm-node current segment as the replay source and directory inode lists for namespace repair.

Integration role:
- Crash-recovery path binding checkpoint state, node footers/marks, directory operations, quota repair, and block remapping into one replay engine.
- Interprets `FSYNC` and `DENT` footer marks produced by node writeback code.

Risks:
- Recovery correctness depends on footer semantics and node chain integrity; this file contains explicit logic for scenarios where inode and dnode ordering differ across checkpoint boundaries.
- `recover_dentry()` may delete conflicting dentries and orphan prior inodes during replay; namespace conflicts are resolved destructively to restore consistency.
- `do_recover_data()` handles `NULL_ADDR`, `NEW_ADDR`, and valid addresses differently; mistakes here would leak blocks or map duplicate ownership.
- Recovery temporarily overrides read-only expectations and later restores `s_flags`; this is delicate mount-state handling.

Study notes:
- The introductory scenario comment is essential; it explains why inode recovery and dentry recovery happen separately.
- Read `find_fsync_dnodes()` together with `__write_node_folio()`/footer marks from `node.c` to see how runtime fsync metadata becomes replay input.
- `check_only` mode in `f2fs_recover_fsync_data()` is a useful control-flow split: detect recoverable state without mutating disk.
