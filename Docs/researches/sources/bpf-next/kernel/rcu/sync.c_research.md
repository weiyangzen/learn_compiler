# Research: sources/bpf-next/kernel/rcu/sync.c

Source group: `group-003928-f3c425513a98`
Grouped report: `Docs/researches/groups/group-003928-f3c425513a98_research.md`

## `sources/bpf-next/kernel/rcu/sync.c`
Provides `rcu_sync`, a lightweight RCU-based reader/writer coordination helper that forces readers off a fast path during an update window, then restores the fast path after grace periods. It is a small state machine optimized for repeated nearby `enter`/`exit` pairs.

Important symbols and configuration:
- State enum: `GP_IDLE`, `GP_ENTER`, `GP_PASSED`, `GP_EXIT`, `GP_REPLAY`.
- `rcu_sync_init()` zeroes the object and initializes the embedded waitqueue.
- `rcu_sync_enter()` increments `gp_count`, transitions `GP_IDLE -> GP_ENTER`, and either waits synchronously via `synchronize_rcu()` for the first transition or blocks on `gp_wait` for already-active transitions.
- `rcu_sync_exit()` decrements `gp_count`; when the last updater exits it either schedules an RCU callback (`GP_PASSED -> GP_EXIT`) or records `GP_REPLAY` so a later callback extends the sequence.
- `rcu_sync_func()` is the callback-driven state reconciler. It either marks readers as safely on slow path (`GP_PASSED`), requeues work for a replayed exit, or returns to `GP_IDLE`.
- `rcu_sync_dtor()` waits on `rcu_barrier()` if callbacks may still be outstanding.

Dependencies and integration:
- Depends on `linux/rcu_sync.h` for the data structure/API shape and on regular RCU (`call_rcu_hurry()`, `synchronize_rcu()`, `rcu_barrier()`).
- Synchronization is via the waitqueue’s internal spinlock (`rss_lock`) plus `gp_count`/`gp_state`.
- Integration role is infrastructural: other code can gate a fast read-side path on `rcu_sync_is_idle()` and use this file to switch readers to a slow path during updates.

Risks and study notes:
- The subtlety is state compression: closely spaced enter/exit pairs intentionally avoid redundant GPs. `GP_REPLAY` is the key “exit arrived while previous exit callback still in flight” case.
- Destructor correctness depends on the invariant that any non-idle state might still have a queued callback; hence the `rcu_barrier()` fallback.
- This file is much simpler than SRCU/Tasks RCU, but it is easy to break by changing when `gp_count` is sampled versus when callbacks are rearmed.
