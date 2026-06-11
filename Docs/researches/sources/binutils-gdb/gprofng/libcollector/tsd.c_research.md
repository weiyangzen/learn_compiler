# Research: sources/binutils-gdb/gprofng/libcollector/tsd.c

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/tsd.c`
- Purpose: thread-specific storage wrapper built on `pthread_key_t`, adapted to libcollector’s expectation of writable per-thread memory blocks.
- Important symbols: hard cap `MAXNKEYS`, arrays `tsd_pkeys[]` and `tsd_sizes[]`, `tsd_nkeys`, destructor `tsd_destructor()`, key creation in `__collector_tsd_create_key()`, and lazy per-thread allocation in `__collector_tsd_get_by_key()`.
- Dependencies/configuration: depends on pthread TSD APIs and the custom heap allocator (`__collector_allocCSize`/`__collector_freeCSize`), using a small header to store allocation size for destructor-time free.
- Integration role: provides the per-thread reentrance/guard storage used by profiling, sync tracing, and lineage code.
- Risks: implementation explicitly ignores the `init`/`fini` callbacks advertised by the API; maximum key count is fixed at 64; `key_index < 0` is meaningless because the type is unsigned; if `pthread_setspecific()` fails after allocation, the new block is leaked.
- Study notes: returned pointers skip an 8-byte header, so callers see zeroed usable storage while the allocator retains size metadata for later cleanup.
