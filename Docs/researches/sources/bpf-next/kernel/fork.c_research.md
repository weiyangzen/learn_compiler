# Research: sources/bpf-next/kernel/fork.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/fork.c`
- Purpose: core process/thread creation and teardown path for the kernel. It allocates `task_struct`, kernel stacks, `mm_struct`, signal/fs/files state, validates clone flags, wires up pid/pidfd/cgroup/scheduler state, and exposes `fork`, `vfork`, `clone`, `clone3`, and `unshare`.
- Important symbols/config: global process accounting (`total_forks`, `nr_threads`, `max_threads`, `process_counts`), lifetime helpers (`dup_task_struct()`, `free_task()`, `__put_task_struct()`), memory helpers (`mm_init()`, `mm_alloc()`, `dup_mm()`, `mmput()`, `__mmdrop()`), clone engine (`copy_process()`, `kernel_clone()`), stack allocation split by `CONFIG_VMAP_STACK` and `THREAD_SIZE`, plus many config-gated fields (`CONFIG_MM_ID`, `CONFIG_SECCOMP`, `CONFIG_FUTEX_PRIVATE_HASH`, `CONFIG_SCHED_MM_CID`, etc.).
- Dependencies: deeply coupled to scheduler, mm, namespaces, cgroups, futex teardown (`futex_exit_release()` / `futex_exec_release()`), pidfd/pidfs, security hooks, ptrace, perf, io_uring, seccomp, uprobes, memcg, lockdep, and arch hooks like `copy_thread()` / `arch_dup_task_struct()`.
- Integration role: `copy_process()` is the central orchestration point; it sequences subsystem-specific `copy_*` helpers, then publishes the new task under `tasklist_lock`, then runs post-fork hooks (`cgroup_post_fork`, `sched_post_fork`, `perf_event_fork`, tracing). `mm_init()` also calls `futex_mm_init()`, tying futex-private-hash state to address-space lifetime.
- Risks: highly failure-path-heavy; correctness depends on exact cleanup ordering and lock/refcount discipline. There are many concurrency-sensitive transitions around lazy TLB cleanup, pidfd reservation, seccomp copy, vfork completion, and task visibility after `tasklist_lock`. Any edit here can introduce leaks, missed wakeups, refcount imbalance, or namespace/security bugs.
- Study notes: trace the hot path in order: `kernel_clone()` -> `copy_process()` -> `copy_mm()/copy_files()/copy_sighand()/copy_signal()` -> `copy_thread()` -> pid allocation -> publication under `tasklist_lock`. Separately study the destruction path `mmput()`/`__mmput()`/`__mmdrop()` and `__put_task_struct()` to understand ownership boundaries.
