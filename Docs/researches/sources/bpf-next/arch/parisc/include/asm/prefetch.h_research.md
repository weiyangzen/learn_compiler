# Research: sources/bpf-next/arch/parisc/include/asm/prefetch.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/prefetch.h`
Optional PA prefetch helpers using load-to-`%r0` idioms, with a PA1.1-specific null-prefetch avoidance path and PA2.0 `prefetchw` using `ldd`. Integration is with the generic prefetch API; generation differences are the key study note.
