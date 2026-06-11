# Research: sources/bpf-next/arch/xtensa/mm/cache.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/cache.c`
- Purpose: Xtensa cache coherency and aliasing management for user pages, executable mappings, and MMU updates.
- Key symbols/config: `PG_arch_1` is repurposed as a cache-clean/dirty/coherency marker depending on aliasing mode. High-aliasing builds use temporary alias mappings and special helpers like `clear_page_alias`, `copy_page_alias`, and per-page icache/dcache synchronization.
- Dependencies/integration: called from page-fault/MMU update paths, highmem helpers, and copy-to/from-user page hooks; relies on `TLBTEMP_BASE_*`, dcache alias macros, and low-level cache asm.
- Risks/study notes: semantics of `PG_arch_1` are architecture-specific and non-obvious. The code mixes pagecache coherency, aliasing avoidance, and executable-page icache sync, so study branches under `DCACHE_WAY_SIZE > PAGE_SIZE` separately.
