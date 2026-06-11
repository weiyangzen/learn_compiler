# Research: sources/bpf-next/ipc/sem.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/sem.c`
- Purpose: SysV semaphore implementation, including creation, control, timed operations, undo tracking, complex/simple locking modes, compat paths, and proc reporting.
- Important symbols/config: `sem`, `sem_array`, `sem_queue`, `sem_undo`, `sem_undo_list`; limits like `SEMMSL_FAST`, `SEMOPM_FAST`, `USE_GLOBAL_LOCK_HYSTERESIS`; barrier notes `SEM_BARRIER_1/2`; core paths `perform_atomic_semop*`, `update_queue`, `__do_semtimedop`, `exit_sem`.
- Dependencies: generic IPC ID layer, RCU, wake_q, security hooks, compat helpers, and namespace-owned semaphore limits in `ipc_namespace`.
- Integration role: implements the SysV semaphore ABI and the per-task `SEM_UNDO` mechanism, with namespace init/exit hooks and `/proc/sysvipc/sem` support.
- Risks: this is the most concurrency-dense file in the set; it mixes per-array and per-semaphore locking, RCU object lifetime, wake_q-based lockless completion, and undo-list sharing across `CLONE_SYSVSEM`; ordering bugs here would be subtle and high impact.
- Study notes: start with the implementation notes and locking comments, then learn `sem_lock`/`sem_unlock`, then `perform_atomic_semop`, then the queued sleep/wakeup/update path.
