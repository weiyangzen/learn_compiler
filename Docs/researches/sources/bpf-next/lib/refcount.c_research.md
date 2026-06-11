# Research: sources/bpf-next/lib/refcount.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/refcount.c`
- Purpose: out-of-line helpers for hardened `refcount_t` operations not implemented purely inline.
- Important symbols: `refcount_warn_saturate()`, `refcount_dec_if_one()`, `refcount_dec_not_one()`, `refcount_dec_and_mutex_lock()`, `refcount_dec_and_lock()`, `refcount_dec_and_lock_irqsave()`.
- Dependencies: `refcount_t`, atomic cmpxchg helpers, mutex/spinlock primitives, `REFCOUNT_SATURATED`, `WARN_ONCE`.
- Integration role: provides safe higher-level decrement patterns and centralized warning behavior for overflow/underflow/use-after-free indications.
- Risks: saturation intentionally leaks instead of wrapping; callers must understand that some helpers return success while leaving the counter saturated to avoid worse corruption.
- Study notes: `refcount_dec_not_one()` is the key predicate used by the lock-taking helpers to cheaply reject the common “not last ref” case before acquiring a lock.
