# Research: sources/bpf-next/arch/powerpc/include/asm/highmem.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/highmem.h`
- Purpose: highmem mapping definitions for PowerPC, including permanent kmap (`pkmap`) geometry and local-kmap hooks.
- Important symbols: `pkmap_page_table`, `PKMAP_ORDER`, `LAST_PKMAP`, `PKMAP_BASE`, `PKMAP_NR()`, `PKMAP_ADDR()`, `flush_cache_kmaps()`, `arch_kmap_local_*` hooks.
- Dependencies/integration: builds on fixmap layout from `asm/fixmap.h`, page-table helpers, and local TLB flushes.
- Risks/study notes: page-size configuration changes PKMAP sizing and alignment behavior significantly; 4K pages use PMD alignment, larger pages keep placement simpler.
