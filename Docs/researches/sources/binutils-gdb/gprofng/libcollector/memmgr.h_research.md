# Research: sources/binutils-gdb/gprofng/libcollector/memmgr.h

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/memmgr.h`
- Purpose: public interface for the custom heap allocator used inside libcollector.
- Important symbols: opaque `Heap`; lifecycle APIs `__collector_newHeap`, `__collector_deleteHeap`, `__collector_mmgr_init_mutex_locks`; allocation APIs `__collector_allocCSize`, `__collector_freeCSize`, `__collector_allocVSize`, `__collector_reallocVSize`.
- Dependencies/configuration: no policy here beyond the API contract; implementation details live in `memmgr.c`.
- Integration role: consumers can allocate fixed-size or resizable objects without depending on the allocator internals.
- Risks: comments document expectations that are stricter than libc allocators, especially for `__collector_reallocVSize` requiring the pointer to originate from the same heap.
- Study notes: header confirms the allocator is intentionally specialized, not general-purpose malloc replacement.
