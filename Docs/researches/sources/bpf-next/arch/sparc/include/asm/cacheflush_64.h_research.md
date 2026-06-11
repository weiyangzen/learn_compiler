# Research: sources/bpf-next/arch/sparc/include/asm/cacheflush_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/cacheflush_64.h`
Purpose: SPARC64 cache/window flush API. Important symbols: `flushw_all`, `flushw_user`, `flush_cache_mm`, `flush_icache_range`, dcache folio APIs, `flush_ptrace_access`, user-page copy wrappers. Dependencies: page/folio code, current `mm`, optional SMP dcache coordination. Integration role: bridges generic MM/usercopy code to SPARC64 register-window and cache coherency requirements. Risks/study notes: some flush macros are intentionally no-ops; icache flush remains needed on spitfire-class CPUs because I-cache does not snoop stores.
