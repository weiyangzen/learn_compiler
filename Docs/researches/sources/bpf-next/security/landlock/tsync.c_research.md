# Research: sources/bpf-next/security/landlock/tsync.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/tsync.c`
Purpose: implements all-or-nothing cross-thread Landlock enforcement for `LANDLOCK_RESTRICT_SELF_TSYNC`. Important symbols: `struct tsync_shared_context`, `struct tsync_work`, `restrict_one_thread()`, task-work callback plumbing, growable work-array helpers (`tsync_works_*`), `schedule_task_work()`, `cancel_tsync_works()`, and `landlock_restrict_sibling_threads()`. Dependencies: cred/task_work/completion/RCU/signal headers and `cred.h`. Integration role: coordinates sibling threads through prepare/barrier/commit phases so a process-wide policy change is consistent even with concurrent thread activity. Risks/study notes: this code is concurrency-dense; it intentionally loops to discover newly spawned siblings, serializes with `exec_update_lock`, and may return `restart_syscall()` or `-ERESTARTNOINTR` behavior under contention/interruption.
