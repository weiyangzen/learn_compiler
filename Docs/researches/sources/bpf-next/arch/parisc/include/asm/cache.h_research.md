# Research: sources/bpf-next/arch/parisc/include/asm/cache.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/cache.h`
Defines cacheline sizes, DMA alignment, cache/TLB helper declarations, cache-info globals, and alternative-patched low-level ops like `pdtlb`, `pitlb`, `asm_io_fdc`, and `asm_syncdma`. It integrates into MM and DMA paths; key risk is that runtime-patched no-op behavior must exactly match detected hardware capabilities.
