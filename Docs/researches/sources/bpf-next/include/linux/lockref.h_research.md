# Research: sources/bpf-next/include/linux/lockref.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lockref.h`
- Purpose: combined spinlock + reference count primitive allowing optimized refcount ops that remain atomic with respect to the lock.
- Important symbols: `struct lockref`, `USE_CMPXCHG_LOCKREF`, `lockref_init`, refcount APIs (`lockref_get`, `lockref_put_return`, `lockref_put_or_lock`, etc.), and `__lockref_is_dead`.
- Dependencies/integration: depends on `spinlock_t`, architecture capability/config for cmpxchg-based fastpath, and bounds-generated `SPINLOCK_SIZE`.
- Risks/study notes: “dead” is encoded as negative `count`; some APIs may return with the spinlock held (`lockref_put_or_lock`), so callers must honor the conditional-acquire contract.
