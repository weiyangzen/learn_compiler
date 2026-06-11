# Research: sources/bpf-next/kernel/locking/rtmutex_api.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/rtmutex_api.c`
- Purpose: exported rtmutex API layer, futex-facing wrappers, sysctl registration for `max_lock_depth`, and PREEMPT_RT substitutions for `struct mutex`.
- Important symbols/config: `max_lock_depth`, `rtmutex_sysctl_table`, `__rt_mutex_lock_common()`, exported APIs `rt_mutex_lock*`, `rt_mutex_trylock()`, `rt_mutex_unlock()`, futex helpers like `rt_mutex_start_proxy_lock()`, `rt_mutex_wait_proxy_lock()`, `rt_mutex_cleanup_proxy_lock()`, and RT mutex-backed `mutex_*` functions under `CONFIG_PREEMPT_RT`.
- Dependencies: includes `rtmutex.c` with `RT_MUTEX_BUILD_MUTEX`, uses lockdep acquire/release wrappers, sysctl registration, wake queues, and task state helpers for proxy/futex paths.
- Integration role: turns the generic rtmutex core into stable kernel APIs and repurposes it as the mutex implementation on RT kernels.
- Risks: proxy lock cleanup has a race-aware “maybe you already own it” contract; futex paths intentionally avoid fastpaths and have different wake/unlock rules; PREEMPT_RT mutex substitution changes semantics of ordinary mutex internals compared with `mutex.c`.
- Study notes: this file is mostly policy/wrapping; deeper behavior still lives in `rtmutex.c`.
