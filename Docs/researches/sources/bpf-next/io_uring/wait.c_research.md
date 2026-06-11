# Research: sources/bpf-next/io_uring/wait.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/wait.c`
- Purpose: blocking wait path for CQ events and opportunistic task_work execution while waiting.
- Important symbols: `io_wake_function()`, `io_run_task_work_sig()`, timer callbacks for min/general timeout wakeups, `io_cqring_wait_schedule()`, `io_cqring_wait()`.
- Dependencies/integration: interacts with shared CQ ring state, deferred-taskrun local work, generic task_work, NAPI busy looping, signal-mask installation, and time namespace translation.
- Risks/study notes: wait behavior depends on `IORING_SETUP_DEFER_TASKRUN`; min-time and absolute timeout handling uses staged hrtimer functions; wait can return success even after timeout/error if CQ tail/head changed before exit.
