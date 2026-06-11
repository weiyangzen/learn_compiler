# Research: sources/bpf-next/io_uring/poll.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/poll.c`
- Purpose: core async poll engine for poll requests and poll-driven retries of other ops.
- Important symbols: ownership/ref protocol in `req->poll_refs` with `IO_POLL_CANCEL_FLAG`, `IO_POLL_RETRY_FLAG`, `IO_POLL_REF_BIAS`; waitqueue plumbing via `io_poll_wake()`, `__io_arm_poll_handler()`, `io_poll_task_func()`; request management via `io_poll_add()`, `io_poll_remove()`, `io_poll_cancel()`, `io_poll_remove_all()`.
- Dependencies/integration: uses VFS `vfs_poll()`, waitqueues, cancel hash table in `ctx->cancel_table`, task_work (`__io_req_task_work_add`), NAPI hooks, and issue metadata from `opdef.h` to arm read/write readiness automatically.
- Risks/study notes: concurrency is the main complexity: ownership controls who may mutate a poll request; double-waitqueue support allocates extra `io_poll`; multishot vs oneshot behavior diverges in completion and reissue paths; update/remove reuses the original request in place, so event mask/user_data edits happen under ring locking.
