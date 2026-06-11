# Research: sources/bpf-next/include/linux/task_work.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/task_work.h`
- Purpose: deferred per-task callback API for running small work items in task context.
- Important symbols: `task_work_func_t`, `init_task_work()`, `enum task_work_notify_mode`, `task_work_pending()`, `task_work_add()`, cancel helpers, `task_work_run()`, `exit_task_work()`.
- Dependencies: list/callback infrastructure and `task_struct` fields from `sched.h`.
- Integration role: used by subsystems needing cleanup or notifications tied to a specific task’s return-to-user/exit path.
- Risks/study notes: `task_work_pending()` is only a `READ_ONCE` on `task->task_works`; correctness depends on the deeper task_work implementation. `exit_task_work()` currently just runs pending work for the current task, despite taking a `task` parameter.
