# Research: sources/bpf-next/kernel/locking/rwbase_rt.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/rwbase_rt.c`
- Purpose: shared RT-specific read/write base logic used by RT rwsems and RT rwlocks.
- Important symbols/config: fastpath `rwbase_read_trylock()`, slowpaths `__rwbase_read_lock()` and `rwbase_write_lock()`, unlock helpers `rwbase_read_unlock()`, `rwbase_write_unlock()`, downgrade `rwbase_write_downgrade()`, and bias constants like `READER_BIAS`/`WRITER_BIAS` assumed from surrounding headers.
- Dependencies: expects macro adapters supplied by includers (`rwsem.c` or `spinlock_rt.c`) for state save/restore, scheduling, signal policy, and rtmutex operations.
- Integration role: implements the common algorithm “RT mutex serializes writers, reader bias allows fast readers, wait_lock protects transitions,” letting different public lock types plug in their surrounding semantics.
- Risks: because behavior is parameterized by macros, identical code compiles into different semantics for rwsems vs rwlocks; atomic ordering on `readers` is essential because readers can bypass inner locks.
- Study notes: read this as a template file, not a standalone TU; meaning comes from the wrapper macros in each includer.
