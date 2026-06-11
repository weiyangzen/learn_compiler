# Research: sources/binutils-gdb/gprofng/src/HeapMap.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HeapMap.cc`
- Purpose: custom allocator/map for tracking live heap allocations and `mmap` intervals.
- Two separate mechanisms:
  - address-hash chains (`allocate`/`deallocate`) map exact allocation address to a `long val`.
  - ordered interval list `mmaps` tracks mapped regions and returns `UnmapChunk` lists describing displaced intervals during `mmap`/`munmap`.
- Important implementation details: object pooling via fixed-size `HeapObj` chunks (`HEAPCHUNKSZ`), address hash `(((x)>>6)%HEAPCHAINS)`, reverse-sorted per-bucket chains.
- `process()` handles overlap cases by splitting existing intervals, returning removed/truncated ranges as `UnmapChunk` nodes.
- Dependencies: local structs in `.cc`, `HeapMap.h`.
- Integration role: low-level state tracker for heap/mmap event processing.
- Risks: complex interval surgery with manual freelists; destructor frees `HeapChunk` wrappers but not the `HeapObj[]` memory they point to, unless `delete c` indirectly owns it elsewhere (not visible here). That is a likely leak in this translation unit.
