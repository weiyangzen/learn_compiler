# Research: sources/bpf-next/include/linux/user_events.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/user_events.h`
Purpose: kernel hooks for task/mm lifetime around user_events tracing. Important symbols: `struct user_event_mm`, `user_event_mm_dup/remove`, inline fork/exec/exit helpers guarded by `CONFIG_USER_EVENTS`. Dependencies: task/mm/workqueue/refcount/list. Integration role: attaches per-mm user-events enablement state and maintains sharing/refcounts across `clone`, `execve`, and exit. Risks: CLONE_VM sharing path increments `tasks` refcount directly, otherwise duplicates state; disabled config silently no-ops. Study notes: current task’s `user_event_mm` is the source of truth in `user_events_fork()`.
