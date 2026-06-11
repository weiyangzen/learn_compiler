# Research: sources/bpf-next/arch/arm/mm/cache-v6.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-v6.S`
ARMv6 cache backend with Harvard-cache assumptions, full-cache flushes, coherent range handling, and DMA maintenance, plus erratum support for 411920. Important symbols are `v6_flush_icache_all`, `v6_coherent_user_range`, the `USER()` faultable cache ops returning `-EFAULT`, and DMA helpers `v6_dma_{inv,clean,flush}_range`. It integrates as the `CPU_CACHE_V6`/`CPU_COPY_V6` era backend and supplies faultable icache/dcache synchronization for executable mappings. Risks/study notes: the backend mixes architectural operations with erratum-specific instruction repetition and user-fault recovery, so both silicon revision and access domain matter.
