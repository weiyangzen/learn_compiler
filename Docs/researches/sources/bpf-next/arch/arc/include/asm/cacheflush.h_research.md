# Research: sources/bpf-next/arch/arc/include/asm/cacheflush.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/cacheflush.h`
ARC cache-flush API surface. Declares global/range/page flush helpers, DMA cache helpers, marks dcache folio flushing as arch-implemented, makes many VIVT-style hooks no-ops, and ensures `copy_to_user_page()` synchronizes I-cache for executable mappings. Integration role is VM, DMA, and breakpoint correctness. Risk: many operations are intentionally NOP depending on cache design, so callers must rely on the right abstraction.
