# Research: sources/bpf-next/arch/loongarch/mm/cache.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/cache.c`
- Purpose: cache hierarchy discovery/initialization, full-cache flushing, machine-check handler setup, and VM protection map definition.
- Important symbols: `cpu_cache_init()` parses `CPUCFG16+` into `current_cpu_data.cache_leaves`; `__flush_cache_all()` flushes inclusive top-level cache or each leaf; `protection_map[]` defines `pgprot` values for VMA permission combinations.
- Dependencies/integration: depends on LoongArch CPUCFG and cache-flush instructions; `DECLARE_VM_GET_PAGE_PROT` exposes the protection map to generic MM.
- Risks: cache geometry parsing is hardware-derived and easy to get wrong; `flush_cache_leaf()` walks sets/ways by synthetic addresses and assumes CSR DMW mapping semantics.
- Study notes: the cache descriptor flags (`PRIVATE`, `INCLUSIVE`, `PRESENT`) are central to how higher-level cache maintenance decides scope.
