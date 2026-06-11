# Research: sources/bpf-next/kernel/futex/requeue.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/requeue.c`
- Purpose: implements futex requeueing, including complex `REQUEUE_PI` behavior where waiters move from a non-PI futex to a PI futex and may acquire the target lock during requeue.
- Important symbols/config: requeue state machine constants `Q_REQUEUE_PI_*`, shared initializer `futex_q_init`, bucket migration helper `requeue_futex()`, PI requeue coordination helpers (`futex_requeue_pi_prepare()`, `futex_requeue_pi_complete()`, `futex_requeue_pi_wakeup_sync()`), atomic handoff `futex_proxy_trylock_atomic()`, main entry `futex_requeue()`, and waiter-side completion `futex_wait_requeue_pi()`.
- Dependencies: futex bucket primitives, PI locking from `pi.c`, wait/wake helpers, `rt_mutex_start_proxy_lock()`, and PREEMPT_RT-specific `rcuwait`.
- Integration role: backs both legacy `FUTEX_REQUEUE` / `FUTEX_CMP_REQUEUE` and PI-aware variants. It is the handshake layer between normal futex waiting and PI lock transfer used by condition-variable style patterns.
- Risks: this is one of the most fragile files. It manages two hash buckets, optional PI-state creation, early wakeups, proxy locking, and PREEMPT_RT constraints where hb locks may sleep. The explicit requeue state machine prevents waiter/requeue races; changing it casually is dangerous.
- Study notes: read the opening PREEMPT_RT comment and the state-transition list carefully; that is the design. Then follow `futex_requeue()` for the requeue-side logic and `futex_wait_requeue_pi()` for the waiter-side synchronization.
