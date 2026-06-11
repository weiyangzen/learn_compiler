# Research: sources/binutils-gdb/gprofng/libcollector/memmgr.c

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/memmgr.c`
- Purpose: custom heap allocator for libcollector, backed by `mmap`, with two allocation modes: fixed-size objects from power-of-two free lists and one variable-size object per chunk.
- Important symbols: `Heap` holds `lock` plus `chain[0]` for chunk list and `chain[1..]` for size-class freelists; `Chunk` tracks `base`, `lo`, `hi`, `size`, `next`; constants `MAXCHAIN`, `ALIGNMENT`, `ALIGN`.
- Dependencies/configuration: uses `collector_mutex_t`, collector logging/debug helpers, and `CALL_UTIL(mmap64_)`/`munmap`; signal masking (`sigprocmask`) is used around heap lock critical sections.
- Integration role: provides the allocator used by other collector subsystems for long-lived internal objects, especially TSD storage and map-tracking structures.
- Risks: fixed-size allocations are capped by `MAXCHAIN`; oversize requests fall into `not_implemented()`; chunks are only returned to the OS at heap destruction, not on individual frees; `__collector_mmgr_init_mutex_locks()` reinitializes the same mutex unconditionally after a `trylock` check; variable-size allocations assume exclusive ownership of a chunk.
- Study notes: `__collector_allocCSize()` rounds to size classes and can reuse freed objects; `__collector_reallocVSize()` only works for pointers equal to a chunk base, matching the “one var-size object per chunk” design.
