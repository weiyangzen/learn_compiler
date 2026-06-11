# Research: sources/bpf-next/include/linux/init_task.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/init_task.h`
Purpose: declarations and small helpers for the statically initialized `init_task` context.  
Important symbols: externs for `init_files`, `init_fs`, `init_nsproxy`, `INIT_PREV_CPUTIME()` macro, `INIT_TASK_COMM`, and `__init_thread_info` section annotation.  
Dependencies/integration: supports early task/process bootstrap and scheduler/task-struct static initialization.  
Risks/study notes: much of the actual structure assembly is elsewhere; this header mainly exposes pieces needed to construct the initial task safely under varying accounting configs.
