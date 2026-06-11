# Research: sources/bpf-next/include/linux/ww_mutex.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/ww_mutex.h`
- Purpose: declares the kernel wound/wait mutex API, a deadlock-avoidance locking scheme for acquiring multiple related locks in arbitrary order.
- Important symbols: `struct ww_class` holds the global stamp counter and lockdep class keys; `struct ww_mutex` wraps either `mutex` or `rt_mutex` depending on `CONFIG_PREEMPT_RT`; `struct ww_acquire_ctx` tracks the current task, acquisition stamp, acquired count, wounded/wait-die state, and several debug/lockdep-only fields.
- Configuration: `DEBUG_WW_MUTEXES` is enabled from mutex or RT mutex debug configs; `WW_MUTEX_BASE` switches implementation between `mutex` and `rt_mutex`; extra state appears under `CONFIG_DEBUG_LOCK_ALLOC` and `CONFIG_DEBUG_WW_MUTEX_SLOWPATH`.
- API shape: inline setup/teardown helpers (`ww_mutex_init`, `ww_acquire_init/done/fini`, `ww_mutex_destroy`, `ww_mutex_is_locked`) surround extern runtime operations (`ww_mutex_lock*`, `ww_mutex_unlock`, `ww_mutex_trylock`). `ww_mutex_lock_slow*()` are readability helpers for the post-`-EDEADLK` retry path.
- Dependencies/integration: built on `<linux/mutex.h>`, `<linux/rtmutex.h>`, lockdep annotations, `current`, and atomic stamps. The lockdep maps in `ww_acquire_ctx` show this header is tightly integrated with kernel lock validation.
- Risks: correctness depends on strict protocol: same class for context and mutex, no mixed contextless/contextful locking, same-task lifecycle for the context, and all locks dropped before slowpath retry. Debug-only state (`contending_lock`, `done_acquire`) suggests many misuse cases are only caught with validation configs enabled.
- Study notes: the key semantic outputs are `0`, `-EDEADLK`, and `-EALREADY`; read callers with those branches in mind. The `stamp` plus `is_wait_die` field shows both wound/wait and wait/die policy selection are encoded at class/context level.
