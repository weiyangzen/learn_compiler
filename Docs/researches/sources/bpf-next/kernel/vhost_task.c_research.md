# Research: sources/bpf-next/kernel/vhost_task.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/vhost_task.c`
- Purpose: specialized kernel worker-task abstraction for vhost, with explicit stop semantics and SIGKILL handling.
- Important symbols: `struct vhost_task`; `vhost_task_create()`, `vhost_task_start()`, `vhost_task_wake()`, `vhost_task_stop()`; worker loop `vhost_task_fn()`.
- Dependencies/config: uses `copy_process()` with thread-like clone flags, completions, signal handling, and a mutex to serialize stop vs kill.
- Integration role: gives vhost a reusable task object that behaves like a user worker thread but stays under kernel control and supports custom cleanup on forced kill.
- Risks: stop/kill races are central; the code explicitly treats SIGKILL as ignorable if stop already won. Lifetime is tied to completion and `put_task_struct()` in `vhost_task_stop()`.
- Study notes: creation only allocates and clones; execution does not begin until `vhost_task_start()` calls `wake_up_new_task()`.
