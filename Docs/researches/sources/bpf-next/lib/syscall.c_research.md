# Research: sources/bpf-next/lib/syscall.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/syscall.c`
- Purpose: inspect another task’s current syscall state by sampling its saved registers while blocked.
- Important symbols: `collect_syscall()` and exported `task_current_syscall()`.
- Dependencies/config: task stack pinning (`try_get_task_stack`), architecture syscall helpers (`syscall_get_nr`, `syscall_get_arguments`, `user_stack_pointer`, `instruction_pointer`), and task inactivity synchronization.
- Integration role: debug/introspection helper for blocked tasks, likely used by procfs, tracing, or diagnostics.
- Risks: inherently race-prone; `task_current_syscall()` double-checks inactivity via `wait_task_inactive()` before and after sampling. If the target moves, caller gets `-EAGAIN`. `nr == -1` is the “not in syscall / exception path” marker.
- Study notes: current-task sampling is a fast special case; remote-task sampling is all about obtaining a stable blocked snapshot.
