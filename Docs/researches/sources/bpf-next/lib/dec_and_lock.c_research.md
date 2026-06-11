# Research: sources/bpf-next/lib/dec_and_lock.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dec_and_lock.c`
- Purpose: implements “decrement refcount and, if it hits zero, return with lock held” primitives.
- Important symbols: `atomic_dec_and_lock`, `_atomic_dec_and_lock_irqsave`, `atomic_dec_and_raw_lock`, `_atomic_dec_and_raw_lock_irqsave`.
- Dependencies/configuration: uses atomic APIs and both regular/raw spinlocks; all functions are exported.
- Integration role: the fast path uses `atomic_add_unless(atomic, -1, 1)` to avoid locking unless the counter was exactly 1; the slow path acquires the lock and performs the final `atomic_dec_and_test`.
- Risks/study notes: comments explicitly reject the naive `atomic_dec_and_test(); spin_lock();` sequence because the decrement-to-zero and lock acquisition must be serialized against concurrent ref takers or teardown paths.
