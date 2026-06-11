# Research: sources/bpf-next/kernel/task_work.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/task_work.c`
- Purpose: per-task deferred callback queueing/cancellation/execution, run when returning to user mode, on signal notification, or during exit.
- Important symbols: `task_work_add()`, `task_work_cancel_match()`, `task_work_cancel_func()`, `task_work_cancel()`, `task_work_run()`, sentinel `work_exited`, optional per-CPU `irq_work_NMI_resume`.
- Dependencies/config: lockless list head uses `try_cmpxchg`; cancellation synchronizes with `task->pi_lock`; notification path depends on `resume_user_mode` helpers and optionally `CONFIG_IRQ_WORK` for `TWA_NMI_CURRENT`.
- Integration role: generic kernel mechanism for “run this in task context later,” used by subsystems that need safe user-return or exit-time execution.
- Risks: queue is LIFO with no ordering guarantees; once `PF_EXITING` drains to `work_exited`, new work is rejected with `-ESRCH`; NMI mode is tightly constrained to current task and IRQ-work-enabled builds.
- Study notes: `task_work_run()` deliberately swaps out the whole list before executing callbacks, then repeats so callbacks may enqueue more work recursively.
