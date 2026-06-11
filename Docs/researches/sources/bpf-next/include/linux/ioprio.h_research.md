# Research: sources/bpf-next/include/linux/ioprio.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/ioprio.h`
- Purpose: helpers for Linux I/O priority classes and mapping scheduler state to default I/O priority.
- Important symbols/config: `IOPRIO_DEFAULT`, `ioprio_valid()`, `task_nice_ioprio()`, `task_nice_ioclass()`, `__get_task_ioprio()`, `get_current_ioprio()`, and `set_task_ioprio()`.
- Dependencies/integration/risks/study notes: depends on scheduler APIs, RT helpers, `iocontext.h`, and UAPI `linux/ioprio.h`. Under `CONFIG_BLOCK`, `__get_task_ioprio()` reads `task->io_context` and asserts locking for non-current tasks; otherwise it returns default. Study the fallback behavior when no explicit ioprio is set.
