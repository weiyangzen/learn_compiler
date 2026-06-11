# Research: sources/bpf-next/include/linux/resume_user_mode.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/resume_user_mode.h`
Purpose: inline helpers for deferring task work until the next return to user mode. `set_notify_resume()` sets `TIF_NOTIFY_RESUME` and kicks the task, while `resume_user_mode_work()` clears the flag, runs pending task work, releases cached keys, handles memcg high throttling, block-cgroup throttling, and rseq slowpath processing. Integration role is central return-to-user plumbing used by multiple subsystems through thread flags rather than direct callbacks. Risks are ordering and context: the barrier comment documents a strict pairing with `task_work_add()`, and any added work here affects every user-mode return path.
