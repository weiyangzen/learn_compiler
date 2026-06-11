## `sources/bpf-next/fs/gfs2/lock_dlm.c`
- Purpose: DLM-backed lock manager implementation for GFS2 glocks plus cluster recovery coordination. It translates GFS2 lock states into DLM modes, drives async AST/BAST completion, and manages first-mounter / recovery blocking via special control locks and LVB state.
- Important symbols/configuration: `gdlm_lock`, `gdlm_put_lock`, `gdlm_cancel`; AST callbacks `gdlm_ast` and `gdlm_bast`; stats helpers `gfs2_update_stats`, `gfs2_update_reply_times`, `gfs2_update_request_times`; recovery path `gfs2_control_func`, `control_mount`, `control_first_done`, `gdlm_recover_prep/slot/done`; exported ops table `gfs2_dlm_ops`. Control-lock LVB format uses generation in first 4 bytes plus jid bitmap at `JID_BITMAP_OFFSET`.
- Dependencies: Linux DLM APIs (`dlm_lock`, `dlm_unlock`, `dlm_new_lockspace`, lockspace callbacks), GFS2 glock/stat structures from `incore.h`, workqueue `gfs2_control_wq`, recovery helpers like `gfs2_recover_set`, and trace/error helpers.
- Integration role: This is the bridge between cluster membership/lockspace events and the GFS2 core. Mount/unmount paths call `gdlm_mount`/`gdlm_unmount`; glock operations call `lm_lock`, `lm_put_lock`, `lm_cancel`; DLM recovery callbacks enqueue GFS2 recovery work and unblock glocks when journal recovery is complete.
- Risks: Heavy state coupling through `ls_recover_*` fields, bitflags, and LVB generations makes races subtle. Several error paths use `BUG()`/`BUG_ON()`, so unexpected DLM states are fatal. Blocking semantics depend on correct `GLF_INITIAL`, `GLF_BLOCKING`, and conversion flag handling; mistakes can corrupt lock ordering or mount recovery behavior.
- Study notes: Read this alongside mount/recovery code to understand the first-mounter protocol. The control-lock LVB is the key distributed state machine: generation tracks recovery epochs, jid bits track journals needing replay.

## `sources/bpf-next/fs/gfs2/log.c`
- Purpose: Core journal/log lifecycle for GFS2: reservation accounting, flush orchestration, AIL management, ordered-data syncing, revoke handling, header writing, shutdown, and the `gfs2_logd` maintenance thread.
- Important symbols/configuration: reservation helpers `gfs2_log_try_reserve`, `gfs2_log_reserve`, `gfs2_log_release`; AIL machinery `gfs2_ail1_flush`, `gfs2_ail1_empty`, `gfs2_ail_drain`; log flush engine `__gfs2_log_flush`, `gfs2_log_flush`; ordered write tracking `gfs2_ordered_write`, `gfs2_ordered_wait`; shutdown path `gfs2_log_shutdown`; thresholds `sd_log_thresh1/2`; minimum flush reservation `GFS2_LOG_FLUSH_MIN_BLOCKS`.
- Dependencies: `lops_before_commit/after_commit` from `lops.h`, metadata I/O and journal bio submission helpers, transaction objects, glock revoke state, writeback APIs, and recovery/header format constants from on-disk headers.
- Integration role: Sits at the center of transaction commit. Transactions reserve blocks here, get converted into on-disk log records via `lops`, and later migrate through AIL1/AIL2 until home-location writeback lets the log tail advance.
- Risks: Correctness relies on delicate accounting between reserved blocks, used blocks, and revoke slots. Withdraw/error handling is intentionally aggressive; once `sd_log_error` or withdrawal occurs, cleanup paths must avoid leaking pinned buffers or transactions. Long retry loops are guarded by 10-minute diagnostics, signaling possible deadlocks or stuck writeback.
- Study notes: The two AIL lists matter: AIL1 means still awaiting in-place writeback; AIL2 means written back but still needed until the tail passes. `__gfs2_log_flush` is the main state machine to trace end-to-end.

## `sources/bpf-next/fs/gfs2/log.h`
- Purpose: Public log/journal interface and a few small inline helpers for ordered mode and flush reservations.
- Important symbols/configuration: `GFS2_LOG_FLUSH_MIN_BLOCKS`; inline `gfs2_ordered_add_inode`; prototypes for reservation, flush, revoke, AIL, and header-write functions; `gfs2_logd` thread entrypoint.
- Dependencies: `incore.h`, `inode.h`, Linux writeback/list primitives.
- Integration role: Shared contract between transaction, inode, recovery, and metadata code. The inline ordered-mode helper adds inodes to `sd_log_ordered` unless journaled-data mode is active.
- Risks: Header is thin, but misuse of reservation/flush APIs is easy because some functions require `sd_log_flush_lock` held and others explicitly require it not held.
- Study notes: Treat this as the map of major journal subsystems; most substantive behavior lives in `log.c` and `lops.c`.

## `sources/bpf-next/fs/gfs2/lops.c`
- Purpose: Implements log operation families for metadata buffers, journaled data buffers, and revokes, plus low-level log bio write/read helpers and journal-head scanning.
- Important symbols/configuration: pin/unpin path `gfs2_pin`, `gfs2_unpin`; log write helpers `gfs2_log_write`, `gfs2_log_submit_write`, `gfs2_log_bmap`; journal scan `gfs2_find_jhead`; descriptor construction `gfs2_get_log_desc`; operation tables `gfs2_buf_lops`, `gfs2_revoke_lops`, `gfs2_databuf_lops`, exported via `gfs2_log_ops[]`.
- Dependencies: buffer/pagecache APIs, bio APIs, mempool `gfs2_page_pool`, metadata helpers, revoke/recovery helpers, and transaction/AIL state from `log.c`.
- Integration role: This is the serialization layer between in-core transaction lists and the on-disk journal format. `log.c` delegates pre/post-commit work here, and recovery code delegates descriptor replay here.
- Risks: The escaping logic for journaled data is delicate; incorrect `GFS2_MAGIC` escape/unescape handling would corrupt replay. There is a suspicious local copy in `gfs2_before_commit` escape path that must preserve the original block bytes exactly. Bio chaining and folio lifetime handling in `gfs2_find_jhead` are also concurrency-sensitive.
- Study notes: `gfs2_before_commit` explains journal record layout well: descriptor blocks first, then referenced payload blocks. `gfs2_log_ops[]` ordering controls both commit emission and replay scanning behavior.

## `sources/bpf-next/fs/gfs2/lops.h`
- Purpose: Declares log-operation interfaces and provides inline dispatchers over the `gfs2_log_ops[]` table.
- Important symbols/configuration: `buf_limit`, `databuf_limit`; dispatchers `lops_before_commit`, `lops_after_commit`, `lops_before_scan`, `lops_scan_elements`, `lops_after_scan`; low-level log helpers declarations.
- Dependencies: `incore.h`, Linux list types, and the `struct gfs2_log_operations` definition from included GFS2 headers.
- Integration role: Decouples the generic log flush/replay engine from concrete operation families in `lops.c`.
- Risks: `lops_after_scan` gates on `lo_before_scan` instead of `lo_after_scan`, which is unusual and worth verifying because it may suppress `after_scan` for implementations lacking `before_scan`.
- Study notes: The inline dispatcher pattern is central to understanding how metadata, revoke, and jdata records participate uniformly in commit and replay.

## `sources/bpf-next/fs/gfs2/main.c`
- Purpose: Module-level init/exit for the GFS2 filesystem and global allocator/workqueue setup.
- Important symbols/configuration: slab constructors `gfs2_init_inode_once`, `gfs2_init_glock_once`, `gfs2_init_gl_aspace_once`; module init/exit `init_gfs2_fs`, `exit_gfs2_fs`; global workqueues `gfs2_recovery_wq`, `gfs2_control_wq`, `gfs2_freeze_wq`; mempool `gfs2_page_pool`.
- Dependencies: glock/quota/recovery/debugfs/sysfs init helpers, VFS `register_filesystem`, slab and workqueue infrastructure.
- Integration role: Bootstraps all shared caches and workers used by mount-time and runtime GFS2 components. `gfs2_control_wq` is especially relevant for DLM recovery coordination in `lock_dlm.c`.
- Risks: Initialization and unwind are long and manual; failure ordering must match object dependencies exactly. Global resources mean bugs here affect all mounted instances, not a single superblock.
- Study notes: This file is mostly lifecycle plumbing; it is useful for locating global caches and workqueues referenced elsewhere.

## `sources/bpf-next/fs/gfs2/meta_io.c`
- Purpose: Metadata buffer and folio I/O layer, including metadata address-space writeback, block lookup/creation, synchronous metadata reads, journal wipe helpers, and metadata readahead.
- Important symbols/configuration: address-space ops `gfs2_meta_aops`, `gfs2_rgrp_aops`; buffer access `gfs2_getbuf`, `gfs2_meta_new`; read path `gfs2_meta_read`, `gfs2_meta_wait`, `gfs2_meta_buffer`; cleanup `gfs2_journal_wipe`, `gfs2_remove_from_journal`; readahead `gfs2_meta_ra`.
- Dependencies: GFS2 glock address spaces, block mapping, transaction/log removal helpers, folio/buffer-head APIs, and tuning via `gt_max_readahead`.
- Integration role: Provides the common metadata block abstraction used by recovery, quota, journal replay, and normal metadata mutation paths. It is also how deleted journaled buffers are scrubbed from in-memory tracking.
- Risks: Locking spans folio locks, buffer locks, `sd_log_lock`, and `sd_ail_lock`; ordering mistakes would deadlock. `gfs2_journal_wipe` and `gfs2_ail1_wipe` directly mutate journal-tracking structures and must stay synchronized with log state invariants.
- Study notes: `gfs2_getbuf` explains how filesystem block numbers map onto per-glock or global metadata address spaces. The metadata read path intentionally bypasses normal file data behavior and works directly with buffer heads.

## `sources/bpf-next/fs/gfs2/meta_io.h`
- Purpose: Small metadata-I/O utility header with buffer clearing/copy helpers, address-space mapping helper, and public prototypes/constants.
- Important symbols/configuration: `gfs2_buffer_clear`, `gfs2_buffer_clear_tail`, `gfs2_buffer_copy_tail`; `gfs2_mapping2sbd`; removal-kind enum `REMOVE_JDATA` / `REMOVE_META`; `buffer_busy` macro.
- Dependencies: `incore.h`, Linux buffer-head and string helpers, address-space ops declared in `meta_io.c`.
- Integration role: Shared support for metadata block manipulation and journal cleanup decisions across log, recovery, and quota code.
- Risks: `buffer_busy` is a low-level state-bit check, not a full synchronization primitive; callers must not overinterpret it.
- Study notes: The header is mostly convenience glue. `gfs2_mapping2sbd` is useful when tracing from a folio/mapping back to the filesystem instance.

## `sources/bpf-next/fs/gfs2/ops_fstype.c`
- Purpose: Superblock/mount/remount/unmount implementation, mount-option parsing, filesystem context handling, and per-filesystem runtime setup/teardown.
- Important symbols/configuration: `init_sbd`, `free_sbd`; on-disk superblock parsing `gfs2_read_super`, `gfs2_read_sb`, `gfs2_check_sb`; locking/bootstrap `init_names`, `gfs2_lm_mount`, `init_locking`; journal/statfs/quota inode setup `init_journal`, `init_statfs`, `init_inodes`, `init_per_node`; mount entry `gfs2_fill_super`, reconfigure `gfs2_reconfigure`; `gfs2_fs_parameters` mount-option table.
- Dependencies: VFS fs_context APIs, glock/lock-manager hooks, recovery/journal/quota/statfs subsystems, workqueue creation, on-disk structure parsing, and per-node metadata lookups.
- Integration role: This is the top-level coordinator that wires together lock manager, journals, statfs, quota, worker threads, and VFS-visible root dentries. It decides when first-mounter recovery happens and when runtime threads start.
- Risks: The mount path is long and stateful, with many partial-init unwind edges. Locking protocol and journal-id initialization must align with `lock_dlm.c`; wrong ordering can leave mounts hanging on `SDF_NOJOURNALID`. Remount disallows many option changes, which is intentional.
- Study notes: Read `gfs2_fill_super` as the high-level control flow for the whole filesystem. `gfs2_fs_parameters` and `gfs2_parse_param` are the authoritative visible mount configuration in this subset.

## `sources/bpf-next/fs/gfs2/quota.c`
- Purpose: Cluster-aware quota caching, local delta accumulation, periodic sync to on-disk quota files, quota lock/LVB refresh, shrinker support, and quotactl handlers.
- Important symbols/configuration: global cache/hash/shrinker state `qd_hash_table`, `gfs2_qd_lru`, `gfs2_qd_shrinker_*`; object lifecycle `qd_get/put`, `slot_get/put`, `bh_get/put`; sync path `qd_grab_sync`, `do_sync`, `gfs2_quota_sync`; enforcement path `gfs2_quota_lock`, `gfs2_quota_check`, `gfs2_quota_change`, `gfs2_quota_unlock`; worker thread `gfs2_quotad`; quotactl ops `gfs2_quotactl_ops`.
- Dependencies: quota glocks and LVBs, local quota-change file `sd_qc_inode`, quota file `sd_quota_inode`, transaction/block allocation helpers, list_lru/shrinker infrastructure, VFS quota APIs.
- Integration role: Implements GFS2’s distributed quota model: transactions write per-node deltas locally, `quotad` periodically folds them into the shared quota file, and glock LVBs cache current quota records for fast checks.
- Risks: Multi-level locking (`qd_lock`, bucket lock, lockref lock, bitmap lock, LRU state) is intricate. Correctness depends on synchronizing in-memory `qd_change`, local qc slots, and shared quota-file updates without leaks or duplicate identifiers. Error handling on quota-file writes feeds into log withdrawal paths.
- Study notes: The key design choice is eventual synchronization, not immediate centralized updates. `do_qc` mutates the local per-node quota-change slot; `do_sync` is what folds accumulated deltas into the global quota file.

## `sources/bpf-next/fs/gfs2/quota.h`
- Purpose: Public quota API surface and a small inline helper for lock-and-check behavior.
- Important symbols/configuration: quota hold/lock/check/change/sync/refresh/init/cleanup prototypes; `NO_UID_QUOTA_CHANGE` / `NO_GID_QUOTA_CHANGE`; inline `gfs2_quota_lock_check`; exported shrinker/hash init declarations.
- Dependencies: VFS quota types, `gfs2_alloc_parms`, `list_lru`.
- Integration role: Used by allocation and inode-manipulation paths to bracket quota-sensitive operations and by mount/teardown code to initialize quota infrastructure.
- Risks: `gfs2_quota_lock_check` acquires quota state and may leave it held on success by design; callers must pair with `gfs2_quota_unlock`.
- Study notes: This header shows the intended high-level call pattern better than `quota.c`, especially for ordinary allocation paths.

## `sources/bpf-next/fs/gfs2/recovery.c`
- Purpose: Journal replay and recovery execution, including log-header validation, descriptor iteration, revoke tracking, statfs recovery, and coordination callbacks back into the lock manager.
- Important symbols/configuration: replay helpers `gfs2_replay_read_block`, `gfs2_revoke_add/check/clean`; log-header parsing `__get_log_header`, `get_log_header`; descriptor walker `foreach_descriptor`; journal cleanup `clean_journal`; worker `gfs2_recover_func`; queue helper `gfs2_recover_journal`; pointer init `gfs2_log_pointers_init`.
- Dependencies: metadata I/O, log/replay operation dispatch from `lops.h`, quota/statfs structures in headers, glock/journal descriptors, recovery workqueue `gfs2_recovery_wq`, and lock-manager callback `lm_recovery_result`.
- Integration role: Runs journal replay when first mounting or recovering failed nodes. It scans descriptors twice, uses `lops` to rebuild metadata/jdata and revoke state, updates statfs side data, writes a clean unmount-style header, and notifies DLM recovery control of success or give-up.
- Risks: Replay correctness depends on matching on-disk descriptor formats exactly and honoring revoke ordering with wraparound logic. Recovery refuses replay on read-only or frozen states in some cases, which changes cluster behavior. Errors often escalate to withdrawal or failed recovery notifications.
- Study notes: The two-pass scan is central: first collect revoke information, then replay non-revoked blocks. `gfs2_recover_func` is the best single entrypoint for understanding end-to-end recovery flow.

## `sources/bpf-next/fs/gfs2/recovery.h`
- Purpose: Recovery subsystem declarations and a tiny block-increment helper for circular journals.
- Important symbols/configuration: inline `gfs2_replay_incr_blk`; replay/revoke/recovery prototypes; exported `gfs2_recovery_wq`.
- Dependencies: `incore.h` and the journal descriptor layout.
- Integration role: Connects recovery logic to replay consumers (`lops.c`, `lock_dlm.c`, mount code).
- Risks: Small surface area; most risk is in callers assuming the circular block helper or replay helpers enforce more validation than they do.
- Study notes: Useful as a checklist of the recovery subsystem’s externally visible entrypoints.
