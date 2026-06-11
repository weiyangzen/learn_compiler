## `sources/bpf-next/fs/gfs2/file.c`
- Purpose: VFS file and directory operation layer for GFS2. It binds Linux `file_operations` and `vm_operations_struct` to clustered locking, iomap-based I/O, fsync, mmap faults, fallocate, ioctl, and optional distributed flock/posix locking.
- Important symbols: `gfs2_llseek`, `gfs2_readdir`, `gfs2_file_read_iter`, `gfs2_file_write_iter`, `gfs2_file_direct_read`, `gfs2_file_direct_write`, `gfs2_file_buffered_write`, `gfs2_page_mkwrite`, `gfs2_fsync`, `gfs2_fallocate`, `gfs2_open_common`, `gfs2_release`, `gfs2_fileattr_get/set`, and the exported `gfs2_file_fops*` / `gfs2_dir_fops*`.
- Configuration and flag handling: `fsflag_gfs2flag[]` maps generic FS flags to GFS2 on-disk inode flags; `GFS2_FLAGS_USER_SET` constrains user-settable bits. `CONFIG_COMPAT` enables `gfs2_compat_ioctl`. `CONFIG_GFS2_FS_LOCKING_DLM` adds distributed `.lock`/`.flock` handlers and async lock-capable fops.
- Dependencies: heavily depends on glock APIs (`gfs2_glock_nq*`, `gfs2_holder_*`), inode helpers (`gfs2_seek_data/hole`, `gfs2_set_aops`, `gfs2_set_inode_flags`), iomap allocation paths, quota/rgrp/transaction helpers, log flushing, and DLM posix/flock helpers when enabled.
- Integration role: this is the operational boundary where VFS-visible reads/writes/mmap/fallocate are translated into clustered semantics. It decides lock mode (`SHARED`, `EXCLUSIVE`, `DEFERRED`), when to force writeback or invalidate cache, and how O_DIRECT falls back to buffered writes beyond EOF or after page-fault retries.
- Risks: many paths intentionally disable page faults while holding glocks and then retry after explicit `fault_in_*`; mistakes here would cause lock-order deadlocks or partial-I/O surprises. Direct I/O is explicitly non-atomic across nodes. `page_mkwrite` and fallocate combine quota, reservation, transaction, and folio state handling, so truncation races and reservation accounting are high-risk areas.
- Study notes: compare buffered vs direct write paths, especially how `IOCB_APPEND`, `IOCB_DSYNC`, and `invalidate_mapping_pages()` preserve clustered/O_DIRECT semantics. The lock-heavy flock/posix sections also show how per-file `struct gfs2_file` state is used to bridge VFS locks with glocks.

## `sources/bpf-next/fs/gfs2/gfs2.h`
- Purpose: tiny common header for basic GFS2-wide constants used across the subsystem.
- Important symbols: `NO_CREATE` / `CREATE`, `NO_FORCE` / `FORCE`, and `GFS2_FAST_NAME_SIZE`.
- Dependencies: none beyond ordinary inclusion; this header is used as a lightweight shared definition point.
- Integration role: `CREATE` is used by glock/inode code when deciding whether lookups may instantiate missing objects. `GFS2_FAST_NAME_SIZE` looks like a compact-name threshold constant, though no use is visible in the provided subset.
- Risks: minimal; the main concern is semantic drift if callers assume different boolean/enum meanings.
- Study notes: this header is intentionally small, so most real subsystem contracts live in `incore.h`, `glock.h`, and `inode.h`.

## `sources/bpf-next/fs/gfs2/glock.c`
- Purpose: core clustered lock manager shim for in-memory “glocks”. It implements glock lookup/creation, holder queuing, grant compatibility, promotion/demotion, async completion handling, LRU disposal, debugfs inspection, and delete/eviction side work.
- Important symbols: `gfs2_glock_get/put`, `gfs2_glock_nq/dq`, `gfs2_glock_async_wait`, `run_queue`, `do_xmote`, `finish_xmote`, `request_demote`, `gfs2_glock_complete`, `gfs2_glock_cb`, `find_insert_glock`, `gfs2_gl_hash_clear`, and the debugfs seq/show helpers.
- Configuration and data structures: uses a global `rhashtable` (`gl_hash_table`) keyed by `struct lm_lockname`; waiters sit in `gl->gl_holders`; shrinker-backed global LRU uses `lru_list`/`lru_count`; workqueues drive delayed processing through `gl_work` and `gl_delete`.
- Dependencies: relies on `incore.h` state bits/struct layouts, `glops` callbacks (`go_sync`, `go_inval`, `go_instantiate`, `go_callback`, `go_xmote_bh`), lock manager ops from `sd_lockstruct.ls_ops`, inode lookup helpers for delete verification, and debugfs/seq_file infrastructure for observability.
- Integration role: this is the central arbitration layer for all higher-level GFS2 operations. File, inode, rgrp, quota, journal, and iopen users all acquire glocks through this machinery, so subsystem correctness depends on its compatibility rules (`may_grant`) and state transitions.
- Risks: very concurrency-sensitive. It mixes `lockref`, RCU, wait bits, workqueue ref passing, cancellation, and async DLM callbacks. Bugs here can produce stuck holders, premature frees, deadlocks, or stale state after recovery/withdrawal. Recursive-lock detection in `add_to_queue()` currently hard-`BUG()`s.
- Study notes: focus first on holder lifecycle (`__gfs2_holder_init` -> `gfs2_glock_nq` -> wait/promote -> `gfs2_glock_dq` -> `gfs2_holder_uninit`). Then study how demotion and DLM replies are serialized through `GLF_LOCK`, `GLF_DEMOTE*`, `GLF_HAVE_REPLY`, and queued work rather than being completed inline.

## `sources/bpf-next/fs/gfs2/glock.h`
- Purpose: public glock API and shared constants for lock states, lock types, request flags, async reply flags, and core helper inlines.
- Important symbols: lock types `LM_TYPE_*`, states `LM_ST_*`, request flags `LM_FLAG_*` plus `GL_*`, reply flags `LM_OUT_*`, `struct lm_lockops`, `struct gfs2_glock_aspace`, holder lifecycle helpers, `gfs2_glock_nq_init`, `glock_needs_demote`, and debug/assertion macros `GLOCK_BUG_ON`, `gfs2_glock_assert_*`.
- Dependencies: includes `incore.h` for `struct gfs2_glock`, `struct gfs2_holder`, glock flags, and operations types; includes `util.h` for assertion helpers.
- Integration role: defines the contract that higher-level code uses to acquire and release glocks, and the contract that a lock manager backend (`lm_lockops`) must satisfy.
- Risks: flag space is dense and semantically overloaded. `LM_FLAG_ANY`, `GL_EXACT`, `GL_NOCACHE`, `GL_ASYNC`, `GL_NOPID`, and `GL_NOBLOCK` materially alter queueing/grant behavior, so misuse at call sites is easy and dangerous.
- Study notes: pair this header with `glock.c`. The comments on compatibility and reply flags are the quickest way to understand later control flow.

## `sources/bpf-next/fs/gfs2/glops.c`
- Purpose: glock-type-specific operations. It provides `gfs2_glock_operations` implementations for inode, rgrp, freeze, iopen, flock, nondisk, quota, and journal glocks, plus AIL flush helpers and inode/rgrp sync/invalidate routines.
- Important symbols: `gfs2_ail_flush`, `gfs2_ail_empty_gl`, `inode_go_sync`, `inode_go_inval`, `inode_go_instantiate`, `inode_go_held`, `rgrp_go_sync`, `rgrp_go_inval`, `freeze_go_callback`, `freeze_go_xmote_bh`, `iopen_go_callback`, and the exported `gfs2_*_glops` objects / `gfs2_glops_list[]`.
- Dependencies: consumes glock core callbacks from `glock.c`, address-space helpers, log/transaction code, rgrp helpers, inode refresh/parsing, security/ACL invalidation, journal header reading, and delete/eviction queueing.
- Integration role: this file is how generic glock state transitions become object-specific behavior. On demote/unlock it flushes metadata/data, drops page cache, invalidates ACL/security state, unmaps shared writable pages, coordinates freeze state, and schedules inode eviction/delete verification.
- Risks: sync/invalidate hooks run during lock state transitions, so any blocking, writeback, or cache invalidation mistake can break coherency across nodes. `inode_go_inval` and `inode_go_sync` are especially critical because they mix metadata mapping, data mapping, AIL state, and mmap interactions.
- Study notes: `gfs2_dinode_in()` is a key decoder for on-disk inode state into `struct gfs2_inode`; it validates type, height, exhash depth, stuffed size, and sets inode flags/aops. This is a good bridge between on-disk format and lock lifecycle.

## `sources/bpf-next/fs/gfs2/glops.h`
- Purpose: declaration header for glock-operation objects and a small public API for glops-related helpers.
- Important symbols: externs for each `gfs2_*_glops`, `gfs2_glops_list[]`, `gfs2_freeze_wq`, plus `gfs2_inode_metasync()` and `gfs2_ail_flush()`.
- Dependencies: depends on `incore.h` for `struct gfs2_glock_operations` and related types.
- Integration role: lets other GFS2 source files select the correct glock behavior tables or call common metadata/AIL flush helpers without depending on `glops.c` internals.
- Risks: low by itself; correctness depends on the consistency of exported operation objects with `LM_TYPE_*` values and glock core expectations.
- Study notes: use this with `incore.h`’s `struct gfs2_glock_operations` definition to map each callback slot to actual implementations in `glops.c`.

## `sources/bpf-next/fs/gfs2/incore.h`
- Purpose: central in-memory type and flag definitions for GFS2. It describes glocks, holders, inodes, resource groups, quota state, transactions, journals, superblock state, lock-manager integration, and numerous state bits/constants.
- Important symbols: `struct gfs2_glock_operations`, `struct gfs2_holder`, `struct gfs2_glock`, `struct gfs2_inode`, `struct gfs2_rgrpd`, `struct gfs2_sbd`, `struct lm_lockname`, `struct lm_lockstruct`, `struct gfs2_alloc_parms`, plus flag enums `GLF_*`, `GIF_*`, `SDF_*`, `DFL_*`, and helpers like `GFS2_I`, `GFS2_SB`, `glock_sbd`, `gfs2_aspace`, `gfs2_glstats_inc`.
- Configuration and layout notes: `struct lm_lockname` is explicitly shaped to avoid interior holes because it is used as an rhashtable key. `struct gfs2_glock` packs state/target/demote/request/reply into bitfields guarded by `gl_lockref.lock`.
- Dependencies: includes broad kernel types (`fs`, `dlm`, `lockref`, workqueues, rhashtable, percpu, buffer heads) and exposes the shared ABI between glock, inode, log, quota, and rgrp code.
- Integration role: this is the structural backbone of the visible subsystem. Nearly every other provided file reads or mutates fields defined here.
- Risks: high coupling. Field ownership is partly implicit via comments rather than type system enforcement, so lock discipline matters. Several flags are cross-file protocols (`GIF_GLOP_PENDING`, `GLF_INSTANTIATE_NEEDED`, `GLF_TRY_TO_EVICT`, `SDF_WITHDRAWN`), and misuse could silently corrupt coherency or teardown paths.
- Study notes: learn this file before tracing control flow elsewhere. The comments on clone bitmaps, recovery flags, and key structure roles are more informative than many function bodies.

## `sources/bpf-next/fs/gfs2/inode.c`
- Purpose: inode lifecycle and namespace operations for GFS2: inode lookup/instantiation, create/link/unlink/rename, symlink resolution, permission and setattr/getattr handling, fiemap/seek helpers, and inode-operation table setup.
- Important symbols: `gfs2_inode_lookup`, `gfs2_lookup_by_inum`, `gfs2_lookupi`, `gfs2_create_inode`, `gfs2_link`, `gfs2_unlink`, `gfs2_rename`, `gfs2_exchange`, `gfs2_permission`, `gfs2_setattr`, `gfs2_getattr`, `gfs2_fiemap`, `gfs2_seek_data`, `gfs2_seek_hole`, `gfs2_update_time`, and inode op tables `gfs2_file_iops`, `gfs2_dir_iops`, `gfs2_symlink_iops`.
- Dependencies: ties together glock management, directory search/update helpers, xattrs/ACL/security initialization, quota and rgrp reservation, transactions, iomap fiemap/seek, and file-operation tables declared in `file.c`/`inode.h`.
- Integration role: this is the VFS inode layer above glocks and below directory/block helpers. It decides when to instantiate from disk, when to acquire iopen vs inode glocks, how to create/tear down dinodes, and how namespace mutations are serialized across multiple glocks and resource groups.
- Risks: namespace mutation paths are complex and failure-heavy. `gfs2_create_inode()` has multi-stage rollback across dinode allocation, glock creation, xattr block setup, security xattrs, directory insertion, and inode cache insertion. `rename`/`exchange` use async multi-glock acquisition and retry on `-ESTALE`, which is subtle but deadlock-avoidant.
- Study notes: `gfs2_inode_lookup()` is the best entry point for understanding inode instantiation protocol: VFS inode cache, inode glock, iopen glock, optional block-type verification, `GLF_INSTANTIATE_NEEDED`, and `glock_set_object()`. Then study `gfs2_create_inode()` as the write-side mirror.

## `sources/bpf-next/fs/gfs2/inode.h`
- Purpose: inode-facing helper declarations and small inlines shared across GFS2.
- Important symbols: `gfs2_is_stuffed`, `gfs2_is_jdata`, `gfs2_is_ordered`, `gfs2_is_writeback`, block accounting helpers `gfs2_set/get/add_inode_blocks`, `gfs2_check_inum`, `gfs2_inum_out`, `gfs2_check_internal_file_size`, and declarations for inode lookup, permission, fileattr, seek, aops setup, and exported file-operations objects.
- Configuration: `CONFIG_GFS2_FS_LOCKING_DLM` selects between distributed-lock fops (`gfs2_file_fops`, `gfs2_dir_fops`) and local-only aliases to `*_nolock`; `gfs2_localflocks()` reflects that choice.
- Dependencies: includes VFS/mm headers plus `util.h`; works with struct types from `incore.h` transitively.
- Integration role: this header exposes the inode/file API surface used by other GFS2 source files and centralizes small semantic helpers for stuffed files, journaled data, and block-count translation.
- Risks: low-level helpers here directly encode on-disk/block-accounting assumptions, especially the `i_blocks` shift conversions and stuffed/jdata checks.
- Study notes: the inline helpers are heavily used in `file.c`, `glops.c`, and `inode.c`; understanding them clarifies many conditionals without reopening on-disk format code.
