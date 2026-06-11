## `sources/bpf-next/fs/jbd2/journal.c`
- Purpose: core JBD2 journal manager for lifecycle, commit-thread scheduling, on-disk superblock handling, feature negotiation, fast-commit coordination, log-space accounting, proc stats, and module-global caches.
- Important symbols: `kjournald2()` drives commit/checkpoint wakeups; `jbd2_journal_*init*`, `jbd2_journal_load()`, `jbd2_journal_destroy()` own journal startup/shutdown; `jbd2_log_start_commit()`, `jbd2_log_wait_commit()`, `jbd2_complete_transaction()` expose commit control; `jbd2_fc_*` controls fast-commit serialization/fallback; `jbd2_journal_write_metadata_buffer()` does shadow/frozen-buffer journal writes with magic escaping; `jbd2_journal_set_features()` / `clear_features()` mutate superblock feature bits and derived limits.
- Dependencies/configuration: relies on `journal_t` / transaction state from `linux/jbd2.h`, block I/O via `buffer_head`/`submit_bh`, kernel thread/timer/waitqueue primitives, procfs, shrinker APIs, and tracepoints. `CONFIG_JBD2_DEBUG` enables runtime debug level and extra assertions. Checksum behavior depends on v1/v2/v3 journal feature bits.
- Integration role: this is the hub that ties transaction logic, recovery, revoke handling, fast commit, checkpoint reclamation, and module cache setup together. Other JBD2 files plug into APIs referenced here such as `jbd2_journal_commit_transaction()`, recovery, revoke tables, and checkpoint cleanup.
- Risks: correctness depends on tight lock ordering between `j_state_lock`, `j_list_lock`, `b_state_lock`, and `j_checkpoint_mutex`; superblock writes must preserve FUA/flush semantics or replay safety breaks; fast-commit state flags (`JBD2_FAST_COMMIT_ONGOING`, `JBD2_FULL_COMMIT_ONGOING`) are easy to mishandle; buffer shadow/frozen-data lifetime bugs would corrupt committed metadata.
- Study notes: follow the startup path `journal_init_common()` -> `journal_load_superblock()` -> `jbd2_journal_load()` -> `journal_reset()` -> `jbd2_journal_start_thread()`, then the commit path `__jbd2_log_start_commit()` -> `kjournald2()` -> commit/checkpoint helpers.

## `sources/bpf-next/fs/jbd2/recovery.c`
- Purpose: journal replay engine for mount-time recovery, including full journal scan, revoke pass, replay pass, and fast-commit replay callback dispatch.
- Important symbols: `jbd2_journal_recover()` runs `PASS_SCAN`, `PASS_REVOKE`, `PASS_REPLAY`; `do_one_pass()` is the transaction walker; `jread()` performs mapped journal block reads with readahead; `jbd2_do_replay()` copies logged blocks back to `j_fs_dev`; `scan_revoke_records()` populates revoke state; `fc_do_one_pass()` delegates fast-commit replay to `j_fc_replay_callback`.
- Dependencies/configuration: depends on `jbd2_journal_bmap()`, revoke APIs from `revoke.c`, checksum helpers, `buffer_head` I/O, and journal feature bits for checksum, 64-bit tags, async commit, and fast commit. Kernel build enables direct blockdev readahead and final `sync_blockdev()` / optional `blkdev_issue_flush()`.
- Integration role: consumes state loaded by `journal.c`, uses revoke tables from `revoke.c`, and establishes the post-recovery transaction/head position that later normal transaction processing uses.
- Risks: stale-vs-corrupt detection uses commit-time monotonicity heuristics after checksum failures, so reasoning is subtle; partial commit blocks may be treated as acceptable in one path; replay writes are only made durable by later sync/flush at the end of recovery; incorrect tag counting or wrap handling would shift the whole replay stream.
- Study notes: trace `PASS_SCAN` first because it defines `info.end_transaction` and `info.head_block`; then inspect how descriptor tags, revoke blocks, and commit blocks advance `next_log_block`.

## `sources/bpf-next/fs/jbd2/revoke.c`
- Purpose: revoke-table implementation for both live commits and recovery, preventing stale logged metadata from replaying onto newly reused blocks.
- Important symbols: `struct jbd2_revoke_record_s` and `struct jbd2_revoke_table_s`; cache/table init/destroy helpers; `jbd2_journal_revoke()` and `jbd2_journal_cancel_revoke()` for live transactions; `jbd2_journal_write_revoke_records()` plus `write_one_revoke_record()` / `flush_descriptor()` for commit-time serialization; `jbd2_journal_set_revoke()`, `test_revoke()`, `clear_revoke()` for recovery.
- Dependencies/configuration: depends on slab caches, hash/list APIs, `journal->j_revoke_lock`, journal feature bits (`REVOKE`, `64bit`, checksum tail support), and descriptor-buffer allocation from `journal.c`.
- Integration role: transaction code calls revoke/cancel paths when blocks are freed or reused; recovery code records revoke entries then consults them before replaying descriptor data.
- Risks: the design assumes the running and committing revoke tables are separated correctly; record lookup/update is concurrency-sensitive and relies on documented ownership rules more than heavy locking; commit-time omission of revoke serialization on abort intentionally frees state without writing, which is correct but easy to misread.
- Study notes: the key invariant is “latest revoke sequence wins”; compare the live-transaction table switch (`jbd2_journal_switch_revoke_table()`) with recovery’s single-table use.

## `sources/bpf-next/fs/jbd2/transaction.c`
- Purpose: handle and transaction machinery for attaching filesystem operations to running JBD2 transactions, enforcing credit limits, managing buffer state transitions, and coordinating inode/data ordering.
- Important symbols: transaction cache init/free; `jbd2__journal_start()`, `jbd2_journal_start_reserved()`, `jbd2_journal_extend()`, `jbd2__journal_restart()`, `jbd2_journal_stop()` implement handle lifecycle; `do_get_write_access()`, `jbd2_journal_get_write_access()`, `get_create_access()`, `get_undo_access()` govern buffer entry into a transaction; `jbd2_journal_dirty_metadata()` marks metadata for logging; `jbd2_journal_forget()` and `jbd2_journal_invalidate_folio()` handle truncation/freeing; inode helpers track ordered-data write/wait ranges.
- Dependencies/configuration: depends on `journal.c` commit controls, revoke APIs, `buffer_head` and folio APIs, lock/wait infrastructure, tracepoints, and memory-allocation context switching with `memalloc_nofs_save()/restore()`.
- Integration role: this is the front-door API used by journaling filesystems; it translates per-operation intent into transaction membership, log credits, journal-head attachment, and eventual commit triggering.
- Risks: many correctness properties depend on state-machine transitions across `b_transaction`, `b_next_transaction`, `b_jlist`, `b_frozen_data`, and `b_committed_data`; credit accounting and reserved-handle accounting are easy regression points; lockless fast path `jbd2_write_access_granted()` is barrier-sensitive; truncate/forget paths intentionally preserve ordering against committing transactions and are subtle.
- Study notes: a useful reading order is handle start/stop, then write-access paths, then buffer list helpers (`__jbd2_journal_file_buffer()`, `__jbd2_journal_refile_buffer()`), then inode/truncate helpers.

## `sources/bpf-next/fs/jffs2/Kconfig`
- Purpose: Kconfig surface for enabling JFFS2 and selecting optional behaviors that alter compiled code and on-flash compatibility.
- Important symbols/configuration: `JFFS2_FS` is the root tristate and depends on `MTD`; optional features include `JFFS2_FS_WRITEBUFFER`, `JFFS2_SUMMARY`, `JFFS2_FS_XATTR`, `JFFS2_FS_POSIX_ACL`, `JFFS2_FS_SECURITY`, and compressor toggles (`ZLIB`, `LZO`, `RTIME`, `RUBIN`); `JFFS2_COMPRESSION_OPTIONS` exposes the default compression-mode choice.
- Dependencies: selects compression and ACL/security support symbols, and gates source inclusion in the Makefile with `CONFIG_*`.
- Integration role: drives binary composition and feature codepaths across JFFS2 sources, including ACL support and summary/write-buffer logic.
- Risks: several options affect media compatibility, especially compressor choice and fast-mount summary usage; `JFFS2_FS_POSIX_ACL` and security labels are unavailable unless `XATTR` is enabled.
- Study notes: treat the help text as part of the ABI story, because it explicitly warns when images may become unreadable by older kernels/bootloaders.

## `sources/bpf-next/fs/jffs2/Makefile`
- Purpose: object list and feature-gated build composition for the JFFS2 module.
- Important symbols/configuration: base `jffs2-y` always includes core files like `build.o`, `background.o`, `fs.o`, `super.o`; optional objects are added for write-buffering, xattrs, security, ACLs, summary, and individual compressors.
- Dependencies: directly mirrors `Kconfig` symbols such as `CONFIG_JFFS2_FS_WRITEBUFFER`, `CONFIG_JFFS2_FS_POSIX_ACL`, and compressor flags.
- Integration role: defines which implementation units become part of `jffs2.o`, so it is the concrete bridge from Kconfig decisions to final binary contents.
- Risks: feature interactions are compile-time, so missing an object here would silently drop capability even if code exists; compression and xattr-related ABI behavior is only present when their objects are linked.
- Study notes: use this file to delimit the reachable subset for any given config before reading individual `.c` files.

## `sources/bpf-next/fs/jffs2/acl.c`
- Purpose: POSIX ACL serialization/deserialization and VFS/xattr glue for JFFS2.
- Important symbols: `jffs2_acl_size()` / `jffs2_acl_count()` compute on-media layout; `jffs2_acl_from_medium()` and `jffs2_acl_to_medium()` convert between JFFS2 ACL records and `struct posix_acl`; `jffs2_get_acl()` / `jffs2_set_acl()` bridge VFS ACL ops to `do_jffs2_getxattr()` / `do_jffs2_setxattr()`; `jffs2_init_acl_pre()` / `post()` split inode-create ACL setup into cache-first then persistence.
- Dependencies/configuration: depends on `linux/posix_acl_xattr.h`, xattr helpers, UID/GID namespace conversion, JFFS2 xprefix constants, and `CONFIG_JFFS2_FS_POSIX_ACL` build gating from `acl.h`/Makefile.
- Integration role: attaches JFFS2 to generic VFS ACL handling while storing ACLs as JFFS2 extended attributes.
- Risks: medium-format parsing is size-sensitive and rejects malformed layouts; `jffs2_set_acl()` may mutate inode mode via `jffs2_do_setattr()` before storing ACL xattrs; `jffs2_init_acl_post()` reads cached ACL pointers from the inode and assumes pre-stage initialization happened correctly.
- Study notes: the on-media format has a short-entry optimization for the first four ACL tag kinds; watch the distinction between access ACL mode updates and default ACL directory-only behavior.

## `sources/bpf-next/fs/jffs2/acl.h`
- Purpose: declares JFFS2 ACL on-media structs and conditionally exposes ACL helper APIs.
- Important symbols: `struct jffs2_acl_entry`, `jffs2_acl_entry_short`, and `jffs2_acl_header` define the serialized record layout; conditional prototypes/stubs expose `jffs2_get_acl`, `jffs2_set_acl`, `jffs2_init_acl_pre`, and `jffs2_init_acl_post`.
- Dependencies/configuration: layout depends on JFFS2 integer types (`jint16_t`, `jint32_t`); `CONFIG_JFFS2_FS_POSIX_ACL` controls whether real functions or no-op/NULL macros are visible.
- Integration role: shared contract between ACL implementation and any JFFS2/VFS code wiring ACL operations into inode or superblock ops.
- Risks: these structs are effectively storage ABI, so field order/width matters; the `NULL` function-style macros in the disabled case mean callers must treat them as optional ops, not callable helpers.
- Study notes: compare this header with `acl.c` to see exactly which fields are present only for `ACL_USER`/`ACL_GROUP`.

## `sources/bpf-next/fs/jffs2/background.c`
- Purpose: background garbage-collection thread management for JFFS2.
- Important symbols: `jffs2_start_garbage_collect_thread()`, `jffs2_stop_garbage_collect_thread()`, `jffs2_garbage_collect_trigger()`, and the worker loop `jffs2_garbage_collect_thread()`.
- Dependencies/configuration: depends on kthread, completion, freezer, signal handling, and external GC policy/work helpers such as `jffs2_thread_should_wake()` and `jffs2_garbage_collect_pass()`.
- Integration role: provides asynchronous space reclamation and wear-management progress after mount, waking when erase/completion state suggests work is needed.
- Risks: stop logic uses signals/completions rather than `kthread_stop()` in the visible path, so signal handling correctness matters; the thread intentionally sleeps/throttles for 50 ms each cycle to reduce starvation, trading latency for fairness; `-ENOSPC` from GC pass permanently aborts the GC thread.
- Study notes: the wakeup path is signal-driven (`SIGHUP`) and guarded by `erase_completion_lock`; freezer handling and signal dequeue logic are central to control flow.

## `sources/bpf-next/fs/jffs2/build.c`
- Purpose: mount-time filesystem construction for JFFS2, including medium scan, inode/link reconstruction, orphan cleanup, xattr subsystem build, eraseblock list allocation, and GC trigger-threshold calculation.
- Important symbols: `jffs2_build_filesystem()` runs the multi-pass build; `jffs2_build_inode_pass1()` increments child link counts from scanned dirents; `jffs2_build_remove_unlinked_inode()` obsoletes unreachable inode nodes and cascades child cleanup; `jffs2_calc_trigger_levels()` derives space thresholds; `jffs2_do_mount_fs()` allocates block state and kicks off summary/build setup.
- Dependencies/configuration: depends on scan/build helpers from other JFFS2 units, xattr subsystem init/clear, summary init/exit, eraseblock and inode-cache structures, and `jffs2_blocks_use_vmalloc()` for large block arrays.
- Integration role: this is the mount-time bridge from raw flash scan results to coherent in-memory JFFS2 state used by normal runtime operations and background GC.
- Risks: multi-pass cleanup is sensitive to link-count bookkeeping and reuses `pino_nlink` for two different meanings during build; directory hardlinks are treated as anomalous and only warned about later; mount memory footprint scales with eraseblock count; error unwinding must free partially built scan dirents and xattr state.
- Study notes: read the comment above `jffs2_build_filesystem()` first, then map each pass to the actual loops; `jffs2_calc_trigger_levels()` is the policy summary for when writes/deletes/GC are allowed.
