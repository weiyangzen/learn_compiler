# Research: sources/bpf-next/include/linux/mutex_types.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mutex_types.h`
- Purpose: defines the concrete `struct mutex` layout for non-RT and PREEMPT_RT kernels.
- Important symbols: `context_lock_struct(mutex)` fields for owner tracking, wait lock, optional optimistic spin queue, debug magic, and lockdep map; RT variant wraps `struct rt_mutex_base`.
- Dependencies/integration: depends on config toggles like `CONFIG_MUTEX_SPIN_ON_OWNER`, `CONFIG_DEBUG_MUTEXES`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_PREEMPT_RT`.
- Risks/study notes: comments explicitly forbid memset/copy-style initialization and document ownership/lifetime rules; layout divergence means code must treat mutexes opaquely and use only the API.
