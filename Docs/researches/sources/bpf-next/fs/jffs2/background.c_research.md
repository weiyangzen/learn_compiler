# Research: sources/bpf-next/fs/jffs2/background.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jffs2/background.c`
- Purpose: background garbage-collection thread management for JFFS2.
- Important symbols: `jffs2_start_garbage_collect_thread()`, `jffs2_stop_garbage_collect_thread()`, `jffs2_garbage_collect_trigger()`, and the worker loop `jffs2_garbage_collect_thread()`.
- Dependencies/configuration: depends on kthread, completion, freezer, signal handling, and external GC policy/work helpers such as `jffs2_thread_should_wake()` and `jffs2_garbage_collect_pass()`.
- Integration role: provides asynchronous space reclamation and wear-management progress after mount, waking when erase/completion state suggests work is needed.
- Risks: stop logic uses signals/completions rather than `kthread_stop()` in the visible path, so signal handling correctness matters; the thread intentionally sleeps/throttles for 50 ms each cycle to reduce starvation, trading latency for fairness; `-ENOSPC` from GC pass permanently aborts the GC thread.
- Study notes: the wakeup path is signal-driven (`SIGHUP`) and guarded by `erase_completion_lock`; freezer handling and signal dequeue logic are central to control flow.
