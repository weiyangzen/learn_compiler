# Research: sources/bpf-next/io_uring/tw.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/tw.c`
- Purpose: task_work execution engine for io_uring, including local deferred-taskrun queues and fallback worker execution.
- Important symbols: `io_fallback_req_func()`, `io_handle_tw_list()`, `tctx_task_work_run()`, `io_req_local_work_add()`, `io_req_normal_work_add()`, `io_move_task_work_from_local()`, `io_run_local_work*()`.
- Dependencies/integration: runs request-specific callbacks such as `io_poll_task_func` and `io_req_rw_complete`; coordinates with per-task `tctx` state, per-ring deferred-taskrun flags, eventfd signaling, and CQ completion flushing.
- Risks/study notes: local-vs-normal task_work split is fundamental: `IORING_SETUP_DEFER_TASKRUN` routes work into per-ring local llists instead of Linux task_work; batching/wakeup thresholds use `cq_wait_nr` and can change observable wake behavior.
