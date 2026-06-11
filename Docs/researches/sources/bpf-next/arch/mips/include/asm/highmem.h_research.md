# Research: sources/bpf-next/arch/mips/include/asm/highmem.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/highmem.h`
- Purpose: MIPS highmem/kmap layout and hooks.
- Important symbols/config: `highstart_pfn/highend_pfn`, `pkmap_page_table`, `LAST_PKMAP`, `PKMAP_NR/ADDR`, TLB flush hooks, and local kmap PTE install/unmap helpers.
- Dependencies/integration/risk: depends on CPU cache-alias properties (`cpu_has_dc_aliases`) and page-table/TLB helpers. Risk is aliasing: `flush_cache_kmaps()` BUGs if D-cache aliases exist.
