# Research: sources/bpf-next/arch/arm64/include/asm/cache.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cache.h`
Purpose: cache geometry/alignment definitions and helpers for cache-type-derived behavior. Key symbols: `L1_CACHE_SHIFT/BYTES`, `ARCH_DMA_MINALIGN`, `arch_slab_minalign()`, `icache_is_aliasing()`, `cache_line_size_of_cpu()`, `arch_compact_of_hwid()`, `read_cpuid_effective_cachetype()`. Depends on CPUID/sysreg helpers, KASAN/MTE config, and cache flag state like `__icache_flags`; integrates with slab, DMA, and cache maintenance code. Risks/study: effective `CTR_EL0.IDC` is synthesized from `CLIDR_EL1`, so callers should prefer the helper over raw register reads.
