# Research: sources/bpf-next/arch/arc/include/asm/cache.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/cache.h`
Defines cache-line sizes, uncached address space, uncached access helpers, cache control register numbers, and I/O coherency register bits. Important config tie-ins are `CONFIG_ARC_CACHE_LINE_SHIFT`, `CONFIG_ARC_HAS_LL64`, and `CONFIG_ARC_HAS_LLSC` for `ARCH_SLAB_MINALIGN=8`. Integration role spans DMA alignment, cache maintenance code, and low-level MMIO-like uncached accesses. Risk: assumptions about uncached top-1G behavior and alignment-sensitive atomic64 embedding.
