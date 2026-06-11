# Research: sources/bpf-next/kernel/futex/pi.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/pi.c`
- Purpose: priority-inheritance futex slow paths, including PI state allocation/caching, owner attachment, kernel-side lock/unlock logic, and state repair when user/kernel ownership diverges.
- Important symbols/config: per-task cache helpers `refill_pi_state_cache()` / `alloc_pi_state()`, refcounted PI object management `get_pi_state()` / `put_pi_state()`, owner attachment `attach_to_pi_state()` / `attach_to_pi_owner()`, acquisition core `futex_lock_pi_atomic()` and `futex_lock_pi()`, unlock path `futex_unlock_pi()`, and consistency repair `fixup_pi_owner()` / `fixup_pi_state_owner()`.
- Dependencies: `rt_mutex` proxy locking, futex hash buckets and waiters, task lookup by vpid, task exit state (`futex_state`, `futex_exit_mutex`), user-space futex word atomics, and robust/exit cleanup defined in `core.c`.
- Integration role: used by `syscalls.c` for `FUTEX_LOCK_PI`, `FUTEX_UNLOCK_PI`, and by `requeue.c` for requeue-to-PI operations. It bridges the userspace futex word and the in-kernel `rt_mutex` owner/waiter model.
- Risks: the code explicitly handles many inconsistent states; comments enumerate valid/invalid combinations of waiter, `pi_state`, owner, TID, and `OWNER_DIED`. Edits here can break priority inheritance, deadlock detection, or owner-exit handling. Several paths intentionally drop and reacquire locks around faults/reschedules, so revalidation is mandatory.
- Study notes: start with the large state table comment, then read `futex_lock_pi_atomic()` and `futex_unlock_pi()`. Those two functions define the kernel/user synchronization model for PI futexes.
