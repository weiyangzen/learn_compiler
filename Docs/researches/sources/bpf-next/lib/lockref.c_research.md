# Research: sources/bpf-next/lib/lockref.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/lockref.c`
- Purpose: lock+refcount primitive with cmpxchg fast paths and spinlock fallback/ownership semantics.
- Important symbols/configuration: `CMPXCHG_LOOP`, `lockref_get()`, `lockref_get_not_zero()`, `lockref_put_return()`, `lockref_put_or_lock()`, `lockref_mark_dead()`, `lockref_get_not_dead()`, gated by `USE_CMPXCHG_LOCKREF`.
- Dependencies/integration: uses packed `lock_count` representation, `try_cmpxchg64_relaxed`, and `arch_spin_value_unlocked()` to avoid taking the embedded spinlock when possible.
- Risks/study notes: `lockref_put_or_lock()` returning `false` means the caller now owns `lockref->lock`; that retained-lock semantic is essential. `lockref_put_return()` has no slow-path decrement fallback here: failure or contention yields `-1`.
