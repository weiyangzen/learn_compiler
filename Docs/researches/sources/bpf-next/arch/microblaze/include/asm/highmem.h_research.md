# Research: sources/bpf-next/arch/microblaze/include/asm/highmem.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/highmem.h`
Purpose: highmem temporary/permanent mapping layout for MicroBlaze. It defines PKMAP sizing/base macros, `flush_cache_kmaps()`, and local TLB flush hooks after kmap map/unmap. Dependencies are `fixmap.h`, `PAGE_SIZE`, and highmem config.
