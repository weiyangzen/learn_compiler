# Research: sources/bpf-next/io_uring/tw.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/tw.h`
- Purpose: task_work declarations and inline policy helpers.
- Important symbols: `io_should_terminate_tw()`, `__io_req_task_work_add()`, `io_run_task_work()`, `io_local_work_pending()`, `io_allowed_defer_tw_run()`, `io_allowed_run_tw()`.
- Dependencies/integration: used broadly by completion and polling code to enqueue work in the correct execution model.
- Risks/study notes: `io_run_task_work()` also services PF_IO_WORKER threads specially, so task_work behavior differs between normal tasks and io-wq workers.
