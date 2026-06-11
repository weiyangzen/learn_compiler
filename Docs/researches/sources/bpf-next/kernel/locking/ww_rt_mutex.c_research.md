# Research: sources/bpf-next/kernel/locking/ww_rt_mutex.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/locking/ww_rt_mutex.c`
- Purpose: RT-backed `ww_mutex` implementation layer, reusing `rtmutex.c` by defining `WW_RT` and exporting the public `ww_mutex_*` operations.
- Important symbols: `ww_mutex_trylock()`, internal `__ww_rt_mutex_lock()`, `ww_mutex_lock()`, `ww_mutex_lock_interruptible()`, `ww_mutex_unlock()`.
- Behavior: resets `ww_ctx->wounded` when no locks are held, rejects recursive acquire with `-EALREADY`, uses `ww_mutex_set_context_fastpath()` on immediate acquisition, and delegates contended paths to `rt_mutex_slowlock()`.
- Dependencies/integration: depends on RT mutex internals (`__rt_mutex_trylock`, `rt_mutex_try_acquire`, `rt_mutex_slowlock`, `__rt_mutex_unlock`) and lockdep nesting via `ww_ctx->dep_map`.
- Risks/study notes: the WW policy is layered onto RT ownership/PI rules, so context bookkeeping must stay aligned with rtmutex acquisition and release ordering.
