# Research: sources/bpf-next/lib/cache_maint.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/cache_maint.c`
- Purpose: registration framework for cache-coherency maintenance providers that can invalidate/writeback memory regions.
- Important symbols: `struct cache_coherency_ops_inst` reference handling, `_cache_coherency_ops_instance_alloc()`, register/unregister helpers, `cpu_cache_invalidate_memregion()`, `cpu_cache_has_invalidate_memregion()`.
- Dependencies/config: uses `kref`, global list protected by `rwsem`, and provider callbacks `wbinv()` plus optional `done()`.
- Integration role: lets multiple hardware-specific coherency drivers participate in a common invalidate workflow over a memregion.
- Risks: capability probe is racy with unregister and documented as advisory only; all providers are invoked serially and any error aborts the sequence.
- Study notes: operation is two-phase across all instances: start invalidation for each, then poll/wait `done()` for each.
