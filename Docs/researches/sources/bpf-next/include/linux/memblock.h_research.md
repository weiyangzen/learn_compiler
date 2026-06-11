# Research: sources/bpf-next/include/linux/memblock.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memblock.h`
This is the early-boot physical memory allocator and region-tracking API. It defines region/type metadata (`memblock_region`, `memblock_type`, `memblock`), region flags (`MEMBLOCK_*`), alloc/reserve/manipulation APIs, many iteration macros over memory/reserved/free ranges, NUMA helpers, and convenience allocation wrappers such as `memblock_alloc*()` and `memblock_phys_alloc*()`.
Dependencies span MM, init, DMA, NUMA, early boot, and optional memtest/KHO scratch features. Integration role is foundational during boot and hotplug preparation; study it in this order: flags/region structs, iterators, allocation helpers; risks are heavy CONFIG branching, subtle PFN rounding semantics for reserved vs memory regions, and the fact that behavior changes once memblock is discarded on architectures that do not keep it.
