# Research: sources/bpf-next/mm/oom_kill.c

Source group: `group-004012-ef20525cfc25`
Grouped report: `Docs/researches/groups/group-004012-ef20525cfc25_research.md`

## `sources/bpf-next/mm/oom_kill.c`
Purpose: global and memcg OOM selection, victim marking/killing, optional panic policy, and MMU-only asynchronous OOM reaping.

Important symbols/configuration:
- Global control: `oom_lock`, `oom_adj_mutex`, `oom_killer_disabled`, `oom_victims`.
- Selection heuristics: `oom_badness()`, `constrained_alloc()`, `select_bad_process()`, `oom_evaluate_task()`.
- Victim lifecycle: `mark_oom_victim()`, `exit_oom_victim()`, `oom_kill_process()`, `__oom_kill_process()`.
- MMU-only reaper path under `CONFIG_MMU`: `oom_reaper` kthread, `queue_oom_reaper()`, `__oom_reap_task_mm()`, `oom_reap_task_mm()`.
- Sysctls under `CONFIG_SYSCTL`: `panic_on_oom`, `oom_kill_allocating_task`, `oom_dump_tasks`.
- User-facing syscall: `process_mrelease()` opportunistically reaps an exiting task’s memory.

Dependencies/integration role:
- Ties together task iteration, memcg scanning, cpuset/mempolicy constraints, notifier hooks, tracepoints, and MM teardown flags such as `MMF_OOM_SKIP` / `MMF_UNSTABLE`.
- Selection honors memcg OOM domains, NUMA/mempolicy eligibility, `oom_score_adj`, and special handling for allocating task preference.
- Reaper integrates with VMA walking and `zap_vma_for_reaping()` to free anonymous/private memory before full exit completes.

Risks:
- Concurrency is central: task/MM references, `task_lock`, `mmap_lock`, RCU iteration, and signal/MM lifetime must align.
- `oom_badness()` is intentionally heuristic; tasks with shared MM, `vfork`, or existing victim state can shift victim choice in ways that are not purely “largest RSS wins”.
- The reaper skips `VM_HUGETLB`/`VM_PFNMAP` and mostly ignores file-backed shared memory, so reclaimed memory may be partial.
- `oom_killer_disable()` is dangerous by design and only safe in narrow kernel-controlled contexts.

Study notes:
- The main control flow is `out_of_memory()` -> `constrained_alloc()` -> victim selection -> `oom_kill_process()`.
- For MMU systems, study how `MMF_OOM_REAP_QUEUED`, `MMF_OOM_SKIP`, and `TIF_MEMDIE` coordinate victim access to reserves and asynchronous reclaim.
