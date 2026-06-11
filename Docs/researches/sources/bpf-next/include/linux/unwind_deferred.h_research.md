# Research: sources/bpf-next/include/linux/unwind_deferred.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/unwind_deferred.h`
Purpose: deferred user-space unwinding control surface, conditioned on `CONFIG_UNWIND_USER`. Important symbols are `UNWIND_PENDING`/`UNWIND_USED` mask bits, task lifecycle hooks, deferred request/cancel/init APIs, and `unwind_reset_info()` which clears per-task unwind state unless pending task_work remains. Dependencies include `task_work`, `unwind_user`, and atomic task-local state from `unwind_deferred_types.h`. Risk: the atomic state machine in `unwind_reset_info()` is subtle and tied to task exit/return-to-user timing; the `!CONFIG_UNWIND_USER` stubs degrade to `-ENOSYS`.
