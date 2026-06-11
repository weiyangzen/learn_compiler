# Research: sources/bpf-next/arch/riscv/include/asm/cacheflush.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cacheflush.h`
Provides icache flush helpers (`fence.i` locally or SMP hooks), dcache cleanliness tracking via `PG_arch_1`, vmalloc cache/TLB coordination, and noncoherent DMA cache-alignment hooks. Dependencies include MM/page types and generic cacheflush; study notes are that icache range flushes degrade to whole-cache flushes and 64-bit vmalloc invalidation uses the `new_vmalloc` per-CPU bitmap array.
