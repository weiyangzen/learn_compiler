# Research: sources/bpf-next/arch/arm/mm/cache-v7m.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-v7m.S`
ARMv7-M cache backend using SCB memory-mapped cache control registers instead of CP15, mirroring the v7 logic for full-cache, coherent range, and DMA maintenance. Important symbols are the `v7m_cacheop` macros, `write_csselr`, `read_ccsidr`, `v7m_flush_dcache_all`, `v7m_coherent_user_range`, and SCB register constants from `asm/v7m.h`. It integrates as `CPU_CACHE_V7M` for Cortex-M-style systems with MMU-less memory-system semantics. Study note: unlike v7-A, fault handling around `USER()` cache ops is much thinner here because the backend is built around memory-mapped maintenance primitives.
