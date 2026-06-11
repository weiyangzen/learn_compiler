# Research: sources/bpf-next/arch/arm/include/asm/highmem.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/highmem.h`
Purpose: ARM highmem mapping definitions and arch-local kmap hooks. Key symbols are `PKMAP_*`, `flush_cache_kmaps()`, optional `ARCH_NEEDS_KMAP_HIGH_GET` logic with config exclusions, and local map/unmap hooks that flush TLBs and possibly dcache for VIVT. Depends on cache topology, fixmap, and TLB helpers; this integrates highmem with ARM cache-aliasing constraints. Risks/study: some config combinations are rejected outright because highmem + SMP + VIVT/V6 TLB constraints are unsupported.
