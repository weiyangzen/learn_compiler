# Research: sources/binutils-gdb/gprofng/src/HeapMap.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HeapMap.h`
- Purpose: declaration of heap allocation/map tracker and returned `UnmapChunk` linked-list node.
- Public API: `allocate`, `deallocate`, `mmap`, `munmap`.
- Private helpers: freelist chunk allocation and unified interval `process`.
- Dependencies: `dbe_types.h`, `vec.h`.
- Study notes: `long val` is opaque payload; semantics depend on caller.
