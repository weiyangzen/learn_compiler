# Research: sources/bpf-next/include/linux/rtmutex.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rtmutex.h`
Purpose: public RT mutex data structures and API, including PI-enabled lock objects, initialization, lock/unlock variants, and lockdep integration. Important symbols: `struct rt_mutex_base`, `struct rt_mutex`, `RT_MUTEX_HAS_WAITERS`, `rt_mutex_owner()`, `rt_mutex_init`, lock/trylock/interruptible/killable/unlock APIs.
Dependencies/integration: uses raw spinlocks, waiter RB trees, task ownership, hrtimer sleepers, and optional debug/lockdep. Risks/study notes: owner pointer may be bit-tagged with waiter state, so direct reads require masking via helpers; base vs full `rt_mutex` layering matters.
