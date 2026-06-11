# Research: sources/bpf-next/arch/arm/kernel/cacheinfo.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/cacheinfo.c`
Purpose: populates ARM cacheinfo from architectural registers and DT fallback data. Important symbols/config: CLIDR/CTR field macros, `cache_line_size_cp15()`, `cache_line_size()`, `detect_cache_level()`, `early_cache_level()`, `init_cache_level()`, and `populate_cache_leaves()`. Dependencies/integration: uses CPUID helpers, `linux/cacheinfo.h`, and OF cache-level queries. Risks/study: only fully supports ARMv7+ CLIDR/CTR format; external unified caches may come only from firmware data.
