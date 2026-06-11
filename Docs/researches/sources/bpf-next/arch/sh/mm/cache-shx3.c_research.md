# Research: sources/bpf-next/arch/sh/mm/cache-shx3.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache-shx3.c`
- Purpose: SH-X3 cache feature enablement.
- Important symbols: `CCR_CACHE_SNM` hardware synonym avoidance and `CCR_CACHE_IBE` I-cache invalidation broadcast; `shx3_cache_init()` toggles these in CCR.
- Dependencies/integration: invoked after SH4 cache init for SH7786/SHX3 types.
- Risks/study notes: enabling hardware synonym avoidance rewrites `boot_cpu_data.*cache.n_aliases` to zero, changing later software cache-coherency behavior.
