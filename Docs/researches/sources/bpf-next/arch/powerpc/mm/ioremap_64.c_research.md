# Research: sources/bpf-next/arch/powerpc/mm/ioremap_64.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/ioremap_64.c`
- Purpose: 64-bit ioremap implementation with early ascending allocator from `ioremap_bot`.
- Important symbols/config: `__ioremap_caller()`, `iounmap()`.
- Dependencies/integration: rejects `H_PAGE_4K_PFN` prot hack, uses generic ioremap after slab, and otherwise maps page-by-page via `early_ioremap_range()`.
- Risks: early mappings only guard against zero/unaligned base and rely on monotonically increasing `ioremap_bot`; no block-map shortcut exists here.
- Study notes: substantially simpler than 32-bit because there is no BAT/block-map path.
