# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix-4k.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix-4k.h`
Purpose: Radix MMU page-table geometry for 4K-page kernels.

Important symbols/configuration: `RADIX_*_INDEX_SIZE`, `RADIX_PTE_FRAG_SIZE_SHIFT/NR`, `RADIX_PMD_FRAG_SIZE_SHIFT/NR`.

Dependencies: None beyond page-size constants.

Integration role: Supplies table sizing/fragmentation parameters used by the generic radix layer.

Risks: Geometry constants are effectively ABI for page-table walks.

Study notes: Pure configuration header.
