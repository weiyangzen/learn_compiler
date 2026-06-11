## `sources/bpf-next/io_uring/openclose.c`
- Purpose: implements `IORING_OP_OPENAT`, `OPENAT2`, `CLOSE`, fixed-fd install, and `PIPE` request prep/issue paths.
- Important symbols: `struct io_open`, `io_openat_force_async()`, `__io_openat_prep()`, `io_openat2()`, `struct io_close`, `io_close()`, `io_install_fixed_fd()`, `struct io_pipe`, `io_pipe_fixed()`, `io_pipe_fd()`.
- Dependencies/integration: uses delayed pathname capture (`delayed_getname*`), VFS open/close helpers (`build_open_flags`, `do_file_open`, `fd_install`, `filp_close`), fixed-file table helpers from `filetable.h`/`rsrc.h`, and ring submit locking around fixed-file mutations.
- Risks/study notes: many ops force async or return `-EAGAIN` on nonblocking submission; open retry logic preserves delayed filename state for cached lookup fallback; close rejects io_uring fds; pipe fixed-slot install has rollback paths that are worth tracing for partial failure behavior.

## `sources/bpf-next/io_uring/openclose.h`
- Purpose: declaration surface for open/close/pipe/fixed-fd-install helpers.
- Important symbols: prep/issue pairs such as `io_openat_prep()` / `io_openat()`, `io_openat2_*`, `io_close_*`, `io_pipe_*`, and `io_install_fixed_fd_*`; `__io_close_fixed()` is exposed for reuse.
- Dependencies/integration: includes `bpf_filter.h` because `io_openat_bpf_populate()` exports open metadata into the BPF request context.
- Risks/study notes: header shows this module spans both normal fd operations and registered/fixed-file management, so callers need to distinguish plain `fd` vs `file_index` semantics correctly.

## `sources/bpf-next/io_uring/poll.c`
- Purpose: core async poll engine for poll requests and poll-driven retries of other ops.
- Important symbols: ownership/ref protocol in `req->poll_refs` with `IO_POLL_CANCEL_FLAG`, `IO_POLL_RETRY_FLAG`, `IO_POLL_REF_BIAS`; waitqueue plumbing via `io_poll_wake()`, `__io_arm_poll_handler()`, `io_poll_task_func()`; request management via `io_poll_add()`, `io_poll_remove()`, `io_poll_cancel()`, `io_poll_remove_all()`.
- Dependencies/integration: uses VFS `vfs_poll()`, waitqueues, cancel hash table in `ctx->cancel_table`, task_work (`__io_req_task_work_add`), NAPI hooks, and issue metadata from `opdef.h` to arm read/write readiness automatically.
- Risks/study notes: concurrency is the main complexity: ownership controls who may mutate a poll request; double-waitqueue support allocates extra `io_poll`; multishot vs oneshot behavior diverges in completion and reissue paths; update/remove reuses the original request in place, so event mask/user_data edits happen under ring locking.

## `sources/bpf-next/io_uring/poll.h`
- Purpose: poll data structures and public poll helper declarations.
- Important symbols: `struct io_poll`, `struct async_poll`, `IO_APOLL_*` return codes, `io_poll_multishot_retry()`.
- Dependencies/integration: shared by pure poll ops and by other ops that arm async poll (`io_arm_apoll`, `io_arm_poll_handler`).
- Risks/study notes: the inline retry helper assumes the caller already owns the poll request; misuse would corrupt the `poll_refs` state machine.

## `sources/bpf-next/io_uring/query.c`
- Purpose: handles `IORING_REGISTER_QUERY` by filling user-provided query headers and payloads.
- Important symbols: `union io_query_data`, `io_query_ops()`, `io_query_zcrx()`, `io_query_scq()`, `io_handle_query_entry()`, `io_query()`.
- Dependencies/integration: depends on UAPI query structs/constants from `linux/io_uring/query.h` and feature constants from core io_uring and `zcrx.h`.
- Risks/study notes: bounded by `IO_MAX_QUERY_SIZE` and `IO_MAX_QUERY_ENTRIES` to limit malformed chains; query walking follows `hdr.next_entry`, so cycles are explicitly capped with `-ERANGE`.

## `sources/bpf-next/io_uring/query.h`
- Purpose: minimal declaration for the query registration handler.
- Important symbols: `io_query(void __user *arg, unsigned nr_args)`.
- Dependencies/integration: consumed by `register.c` for `IORING_REGISTER_QUERY`, including blind registration mode.
- Risks/study notes: small header, but it marks query as a registration-side feature rather than a normal SQE opcode.

## `sources/bpf-next/io_uring/refs.h`
- Purpose: request refcount helpers for `struct io_kiocb`.
- Important symbols: `REQ_F_REFCOUNT` contract, overflow guard macro `req_ref_zero_or_close_to_overflow`, `req_ref_inc_not_zero()`, `req_ref_put_and_test*()`, `io_req_set_refcount()`.
- Dependencies/integration: used by timeout and other long-lived async paths that need explicit request lifetime management.
- Risks/study notes: warnings enforce that refcount helpers are only used when `REQ_F_REFCOUNT` is set; the overflow check mirrors MM-style defensive ref handling.

## `sources/bpf-next/io_uring/register.c`
- Purpose: implements the `io_uring_register` syscall dispatcher and many registration sub-operations.
- Important symbols: `io_probe()`, personality register/unregister, restriction parsing (`io_parse_restrictions`, `io_register_restrictions*`), iowq affinity/worker limit registration, clock registration, ring resize (`io_register_resize_rings()`), memory region registration, `__io_uring_register()`, `io_uring_register_blind()`, syscall entrypoint.
- Dependencies/integration: central fan-out to files/buffers/resource registration (`rsrc.c`), SQPOLL (`sqpoll.c`), task context/ring-fd registration (`tctx.c`), query/zcrx/BPF filter subsystems, and region/mmap code.
- Risks/study notes: this file mixes pure metadata ops with heavyweight state changes; ring resize is especially delicate because it swaps mmap-visible shared memory under locks and RCU; restrictions have both per-ring and per-task blind registration paths with capability/no_new_privs checks.

## `sources/bpf-next/io_uring/register.h`
- Purpose: small public declarations for register-related helpers used elsewhere.
- Important symbols: `io_eventfd_unregister()`, `io_unregister_personality()`.
- Dependencies/integration: lets other compilation units call unregister paths without pulling the large dispatcher.
- Risks/study notes: narrow surface suggests most register logic is intentionally private to `register.c`.

## `sources/bpf-next/io_uring/rsrc.c`
- Purpose: manages registered files/buffers, memory accounting, fixed-buffer import, buffer cloning, and runtime resource updates.
- Important symbols: memory accounting (`io_account_mem`, `io_unaccount_mem`), node/cache helpers (`io_rsrc_node_alloc`, `io_rsrc_cache_init`), registration/update APIs (`io_sqe_files_register`, `io_sqe_buffers_register`, `io_register_rsrc*`, `io_files_update*`), fixed-buffer import (`io_import_reg_buf`, `io_import_reg_vec`), clone path (`io_register_clone_buffers`), and kernel-bvec registration for `io_uring_cmd`.
- Dependencies/integration: ties into file table management, user page pinning, iov/bvec iter setup, fixed-fd installation from `openclose.c`, ring registration opcodes from `register.c`, and request buffer selection/import paths in `rw.c` and `uring_cmd.c`.
- Risks/study notes: this is a high-risk ownership file: page pinning/accounting, compound-folio coalescing, shared buffer refcounts across rings, sparse registration semantics, and index-alloc update behavior all need careful tracing; buffer cloning only allows shared accounting when `ctx->user` and `mm_account` match.

## `sources/bpf-next/io_uring/rsrc.h`
- Purpose: resource-layer types and APIs for registered files/buffers.
- Important symbols: `struct io_rsrc_node`, `struct io_mapped_ubuf`, `struct io_imu_folio_data`, `IORING_RSRC_FILE`, `IORING_RSRC_BUFFER`, lookup/reset/put inlines, import helpers, registration helpers, and vector helpers.
- Dependencies/integration: shared by open/close, splice, rw, uring_cmd, and register paths.
- Risks/study notes: `io_put_rsrc_node()` and `io_reset_rsrc_node()` require `ctx->uring_lock`; that locking requirement is critical because node refs are plain integers, not atomic/refcount_t.

## `sources/bpf-next/io_uring/rw.c`
- Purpose: main read/write engine for scalar, vectored, fixed-buffer, multishot-read, and iopoll paths.
- Important symbols: `struct io_rw`, async import/recycle helpers, prep variants (`io_prep_read*`, `io_prep_write*`), execution paths (`io_read`, `io_write`, `io_read_fixed`, `io_write_fixed`, `io_read_mshot`), completion callbacks (`io_complete_rw*`, `io_req_rw_complete`), and iopoll loop (`io_do_iopoll`).
- Dependencies/integration: uses fixed-buffer import from `rsrc.c`, buffer selection from `kbuf.h`, poll support from `poll.c`, alloc caches, fsnotify, kiocb/file ops, and task_work completion from `tw.c`.
- Risks/study notes: behavior changes heavily with flags: NOWAIT, IOPOLL, fixed buffers, provided buffers, metadata PI, multishot, and buffered retry via page waitqueue; partial IO reissue logic restores iter/meta state explicitly, which is central to correctness.

## `sources/bpf-next/io_uring/rw.h`
- Purpose: declarations and async state structure for read/write requests.
- Important symbols: `struct io_async_rw`, `struct io_meta_state`, exported prep/issue functions, cleanup hooks, `io_rw_cache_free()`.
- Dependencies/integration: shared between request prep/issue code and alloc-cache management.
- Risks/study notes: `struct io_async_rw` overlays buffered-IO waitqueue state with metadata state in a union, so callers must keep those modes mutually exclusive.

## `sources/bpf-next/io_uring/slist.h`
- Purpose: internal singly-linked list helpers for work lists used in io-wq/task-work style queues.
- Important symbols: iteration macros, `wq_list_add_tail`, `wq_list_cut`, `wq_stack_add_head`, `wq_stack_extract`, `wq_next_work`.
- Dependencies/integration: depends on `io_wq_work_node` / `io_wq_work_list` / `io_wq_work` definitions from `io_uring_types.h`.
- Risks/study notes: simple container logic, but ordering uses `WRITE_ONCE` only on list head publication; callers are responsible for higher-level synchronization.

## `sources/bpf-next/io_uring/splice.c`
- Purpose: implements `IORING_OP_SPLICE` and `IORING_OP_TEE`.
- Important symbols: `struct io_splice`, `__io_splice_prep()`, `io_splice_get_file()`, `io_tee()`, `io_splice()`, `io_splice_cleanup()`.
- Dependencies/integration: uses VFS splice helpers (`do_tee`, `do_splice`), normal vs fixed input-fd lookup through `filetable.h`/`rsrc.h`, and request cleanup for acquired fixed-file nodes.
- Risks/study notes: always forces async and warns on nonblocking issue; fixed-input mode bumps resource-node refs and requires cleanup; completion treats short splice/tee as failure by comparing `ret != sp->len`.

## `sources/bpf-next/io_uring/splice.h`
- Purpose: declarations for splice/tee prep, issue, and cleanup.
- Important symbols: `io_tee_*`, `io_splice_*`.
- Dependencies/integration: consumed by opcode dispatch code elsewhere.
- Risks/study notes: cleanup function is part of the contract because fixed-file input may hold a resource-node reference.

## `sources/bpf-next/io_uring/sqpoll.c`
- Purpose: submission-queue polling thread implementation and shared-SQPOLL attachment logic.
- Important symbols: `struct io_sq_data` lifecycle helpers (`io_sq_thread_park`, `unpark`, `stop`, `io_put_sq_data`), attach/get helpers, worker loop `io_sq_thread()`, per-ctx submission helper `__io_sq_thread()`, task_work draining `io_sq_tw()`, and creation/affinity APIs.
- Dependencies/integration: coordinates with `tctx.c` for task contexts, `wait`/`napi`/`cancel`/`io_submit_sqes`, and registration paths that may park the SQ thread during resize or worker-limit changes.
- Risks/study notes: parking/unparking uses both `state` bits and `park_pending`; the thread may service multiple rings, so fairness caps and wakeup-flag management matter; attach path enforces same `tgid`.

## `sources/bpf-next/io_uring/sqpoll.h`
- Purpose: SQPOLL shared-state definition and API declarations.
- Important symbols: `struct io_sq_data`, `sqpoll_task_locked()`, creation/stop/park/unpark/affinity helpers.
- Dependencies/integration: used by register, ring setup/teardown, and SQPOLL runtime code.
- Risks/study notes: `sqpoll_task_locked()` requires `sqd->lock`; many callers rely on that lock/RCU pairing for safe thread pointer access.

## `sources/bpf-next/io_uring/statx.c`
- Purpose: async `statx` request prep/issue/cleanup.
- Important symbols: `struct io_statx`, `io_statx_prep()`, `io_statx()`, `io_statx_cleanup()`.
- Dependencies/integration: uses delayed pathname capture from `../fs/internal.h` and calls `do_statx()`.
- Risks/study notes: rejects fixed-file requests, always forces async, and stores both lookup flags and user result buffer directly from the SQE.

## `sources/bpf-next/io_uring/statx.h`
- Purpose: declarations for `statx` support.
- Important symbols: `io_statx_prep`, `io_statx`, `io_statx_cleanup`.
- Dependencies/integration: part of the opcode dispatch surface.
- Risks/study notes: cleanup is necessary because prep defers pathname lifetime.

## `sources/bpf-next/io_uring/sync.c`
- Purpose: implements sync-style file ops: `sync_file_range`, `fsync`, and `fallocate`.
- Important symbols: `struct io_sync`, `io_sfr_prep()/io_sync_file_range()`, `io_fsync_prep()/io_fsync()`, `io_fallocate_prep()/io_fallocate()`.
- Dependencies/integration: uses VFS sync/allocation helpers and `fsnotify_modify()` after successful fallocate.
- Risks/study notes: all issue paths require blocking context and mark `REQ_F_FORCE_ASYNC`; prep validation is mostly SQE field sanity plus flag filtering for `IORING_FSYNC_DATASYNC`.

## `sources/bpf-next/io_uring/sync.h`
- Purpose: declarations for sync-style opcode handlers.
- Important symbols: prep/issue pairs for sync-file-range, fsync, and fallocate.
- Dependencies/integration: included by central opcode dispatch.
- Risks/study notes: no extra state is exposed; semantics live entirely in `sync.c`.

## `sources/bpf-next/io_uring/tctx.c`
- Purpose: per-task io_uring context management, io-wq creation, ctx<->task membership tracking, registered ring-fd handling, and forked restriction cloning.
- Important symbols: `io_uring_alloc_task_context()`, `__io_uring_add_tctx_node*()`, `io_uring_del_tctx_node()`, `io_uring_clean_tctx()`, ring-fd register/unregister helpers, `__io_uring_fork()`.
- Dependencies/integration: interacts with `io_wq`, ring restrictions/BPF filters, SQPOLL setup, and register opcodes that use registered ring fds.
- Risks/study notes: xarray `tctx->xa` is the authoritative mapping from ctx to task-node; add/remove ordering with `ctx->tctx_lock` matters for cancellation and worker-limit propagation; ring-fd registration validates that targets are themselves io_uring fds.

## `sources/bpf-next/io_uring/tctx.h`
- Purpose: declarations and fast-path inline for associating the current task with a ring context.
- Important symbols: `struct io_tctx_node`, `io_uring_add_tctx_node()`, add/remove/cleanup declarations, ring-fd register/unregister declarations.
- Dependencies/integration: used from submission paths that need to ensure the current task has a `tctx`.
- Risks/study notes: the inline fast path caches the last used ctx in `tctx->last`; study this when reasoning about submission-side per-task overhead.

## `sources/bpf-next/io_uring/timeout.c`
- Purpose: timeout, linked-timeout, timeout update/remove, and timeout cancellation logic.
- Important symbols: `struct io_timeout`, `struct io_timeout_rem`, timer callbacks `io_timeout_fn()` / `io_link_timeout_fn()`, prep paths `io_timeout_prep()` / `io_link_timeout_prep()` / `io_timeout_remove_prep()`, issue paths `io_timeout()`, `io_timeout_remove()`, flush/cancel helpers, and link-disarm helpers.
- Dependencies/integration: uses `refs.h` for linked-timeout request lifetime, task_work completions from `tw.c`, cancel matching from `cancel.h`, and per-ring timeout lists/locks.
- Risks/study notes: there are three distinct modes to separate: pure timeouts, CQ-sequence-counted timeouts (`off`/`target_seq`), and linked timeouts attached to another request; multishot timeouts rearm by posting `IORING_CQE_F_MORE` and requeueing the hrtimer.

## `sources/bpf-next/io_uring/timeout.h`
- Purpose: timeout async state definition and public timeout APIs.
- Important symbols: `struct io_timeout_data`, declarations for flush/cancel/kill/queue/disarm plus prep/issue/remove functions.
- Dependencies/integration: shared by timeout implementation and generic cancellation/completion code.
- Risks/study notes: `io_timeout_data` owns the `hrtimer`, so request async-data lifetime is part of timeout correctness.

## `sources/bpf-next/io_uring/truncate.c`
- Purpose: implements async `ftruncate`.
- Important symbols: `struct io_ftrunc`, `io_ftruncate_prep()`, `io_ftruncate()`.
- Dependencies/integration: calls `do_ftruncate()` and forces async execution.
- Risks/study notes: prep rejects most SQE side fields; issue path treats all nonblocking submission as unexpected via `WARN_ON_ONCE`.

## `sources/bpf-next/io_uring/truncate.h`
- Purpose: declarations for `ftruncate` request support.
- Important symbols: `io_ftruncate_prep`, `io_ftruncate`.
- Dependencies/integration: opcode dispatch surface only.
- Risks/study notes: minimal header; no cleanup path because prep captures only scalar state.

## `sources/bpf-next/io_uring/tw.c`
- Purpose: task_work execution engine for io_uring, including local deferred-taskrun queues and fallback worker execution.
- Important symbols: `io_fallback_req_func()`, `io_handle_tw_list()`, `tctx_task_work_run()`, `io_req_local_work_add()`, `io_req_normal_work_add()`, `io_move_task_work_from_local()`, `io_run_local_work*()`.
- Dependencies/integration: runs request-specific callbacks such as `io_poll_task_func` and `io_req_rw_complete`; coordinates with per-task `tctx` state, per-ring deferred-taskrun flags, eventfd signaling, and CQ completion flushing.
- Risks/study notes: local-vs-normal task_work split is fundamental: `IORING_SETUP_DEFER_TASKRUN` routes work into per-ring local llists instead of Linux task_work; batching/wakeup thresholds use `cq_wait_nr` and can change observable wake behavior.

## `sources/bpf-next/io_uring/tw.h`
- Purpose: task_work declarations and inline policy helpers.
- Important symbols: `io_should_terminate_tw()`, `__io_req_task_work_add()`, `io_run_task_work()`, `io_local_work_pending()`, `io_allowed_defer_tw_run()`, `io_allowed_run_tw()`.
- Dependencies/integration: used broadly by completion and polling code to enqueue work in the correct execution model.
- Risks/study notes: `io_run_task_work()` also services PF_IO_WORKER threads specially, so task_work behavior differs between normal tasks and io-wq workers.

## `sources/bpf-next/io_uring/uring_cmd.c`
- Purpose: generic `uring_cmd` support, including prep, completion, cancelability, SQE copying, fixed-buffer import, and multishot CQE helpers.
- Important symbols: async cache cleanup (`io_cmd_cache_free`, `io_req_uring_cleanup`), cancelable tracking (`io_uring_cmd_mark_cancelable`, `io_uring_try_cancel_uring_cmd`), completion helper `__io_uring_cmd_done()`, prep/issue (`io_uring_cmd_prep`, `io_uring_cmd`), fixed import helpers, multishot helpers (`io_cmd_poll_multishot`, `io_uring_cmd_buffer_select`, `io_uring_mshot_cmd_post_cqe`).
- Dependencies/integration: bridges file `f_op->uring_cmd*` methods with io_uring request lifecycle, uses `rsrc.c` fixed-buffer import, `kbuf` provided-buffer machinery, and poll arming for multishot notification.
- Risks/study notes: completion path must remove cancelable registration before posting CQEs; `IORING_SETUP_SQE128`/`CQE32` materially change copied SQE size and completion layout; multishot support is tightly coupled to provided-buffer selection semantics.

## `sources/bpf-next/io_uring/uring_cmd.h`
- Purpose: declarations and async-state struct for `uring_cmd`.
- Important symbols: `struct io_async_cmd`, prep/issue/cleanup declarations, cancellation helper, multishot CQE32 helper, command-cache free helper.
- Dependencies/integration: shared by generic core and individual drivers using `io_uring/cmd.h`.
- Risks/study notes: `struct io_async_cmd` stores two SQEs, reflecting SQE128 support and deferred SQE copy requirements.

## `sources/bpf-next/io_uring/wait.c`
- Purpose: blocking wait path for CQ events and opportunistic task_work execution while waiting.
- Important symbols: `io_wake_function()`, `io_run_task_work_sig()`, timer callbacks for min/general timeout wakeups, `io_cqring_wait_schedule()`, `io_cqring_wait()`.
- Dependencies/integration: interacts with shared CQ ring state, deferred-taskrun local work, generic task_work, NAPI busy looping, signal-mask installation, and time namespace translation.
- Risks/study notes: wait behavior depends on `IORING_SETUP_DEFER_TASKRUN`; min-time and absolute timeout handling uses staged hrtimer functions; wait can return success even after timeout/error if CQ tail/head changed before exit.

## `sources/bpf-next/io_uring/wait.h`
- Purpose: declarations and small helpers for CQ waiting.
- Important symbols: `IO_CQ_WAKE_INIT`, `IO_CQ_WAKE_FORCE`, `struct ext_arg`, `io_cqring_wait()`, `io_run_task_work_sig()`, CQ event counting helpers.
- Dependencies/integration: used by enter/wait paths and local task_work wake logic.
- Risks/study notes: `IO_CQ_WAKE_INIT` deliberately exceeds any valid waiter threshold so local task_work wakeups can cheaply skip unnecessary `wake_up()` calls.

## `sources/bpf-next/io_uring/waitid.c`
- Purpose: async `waitid` implementation using child-exit waitqueues and task_work completion.
- Important symbols: `struct io_waitid`, `struct io_waitid_async`, `io_waitid_prep()`, `io_waitid()`, callback `io_waitid_cb()`, waitqueue wake function `io_waitid_wait()`, cancellation/removal helpers.
- Dependencies/integration: uses kernel wait helpers from `../kernel/exit.h`, cancellation infrastructure, compat siginfo copyout, and ring-side hash tracking in `ctx->waitid_list`.
- Risks/study notes: request state is protected by a custom `refs` atomic with cancel bit and ownership semantics similar to poll; the async path can rearm on `-ERESTARTSYS`, so race handling between wakeup and cancel is central.

## `sources/bpf-next/io_uring/waitid.h`
- Purpose: declarations and async wrapper struct for `waitid`.
- Important symbols: `struct io_waitid_async`, prep/issue/cancel/remove-all declarations.
- Dependencies/integration: shared with cancel/exit-related core logic.
- Risks/study notes: the exported remove-all API shows waitid requests participate in task/ring-wide cancellation sweeps.

## `sources/bpf-next/io_uring/xattr.c`
- Purpose: async get/set xattr support for fd-based and pathname-based variants.
- Important symbols: `struct io_xattr`, cleanup/finish helpers, shared prep helpers `__io_getxattr_prep()` / `__io_setxattr_prep()`, public prep/issue pairs for `fgetxattr`, `getxattr`, `fsetxattr`, `setxattr`.
- Dependencies/integration: uses delayed pathname capture, kernel xattr import/copy helpers, VFS xattr operations, and per-request cleanup for allocated name/value buffers.
- Risks/study notes: both get and set paths allocate/copy kernel-side xattr metadata during prep and always force async; cleanup must free delayed filename, copied name, and optional value buffer.

## `sources/bpf-next/io_uring/xattr.h`
- Purpose: declarations for xattr prep/issue/cleanup functions.
- Important symbols: `io_xattr_cleanup`, prep/issue pairs for file/path get/set xattr.
- Dependencies/integration: opcode dispatch surface for xattr operations.
- Risks/study notes: explicit cleanup export signals that prep owns dynamic allocations beyond simple scalar request state.
