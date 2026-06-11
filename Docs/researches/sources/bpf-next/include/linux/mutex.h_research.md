# Research: sources/bpf-next/include/linux/mutex.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mutex.h`
- Purpose: public mutex API and initialization/locking macros for sleeping mutual exclusion.
- Important symbols: `mutex_init`, `DEFINE_MUTEX`, `mutex_lock*`, `mutex_trylock`, `mutex_unlock`, `atomic_dec_and_mutex_lock`, `devm_mutex_init`, and lock-guard helpers from `linux/cleanup.h`.
- Dependencies/integration: behavior splits on `CONFIG_PREEMPT_RT` and `CONFIG_DEBUG_LOCK_ALLOC/CONFIG_DEBUG_MUTEXES`; underlying storage comes from `mutex_types.h`.
- Risks/study notes: initialization path is configuration-sensitive (`mutex_init_generic`, lockdep init, RT init); API contracts are stricter than spinlocks and intended only for process context. Guard macros imply newer scoped-locking style is available and part of the intended integration surface.
