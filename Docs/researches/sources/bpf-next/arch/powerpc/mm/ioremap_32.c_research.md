# Research: sources/bpf-next/arch/powerpc/mm/ioremap_32.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/ioremap_32.c`
- Purpose: 32-bit ioremap implementation with early descending allocator and BAT/block-map awareness.
- Important symbols/config: `__ioremap_caller()`, `ioremap_wt()`, `iounmap()`.
- Dependencies/integration: consults `_ISA_MEM_BASE`, `p_block_mapped()/v_block_mapped()`, `page_is_ram()`, `generic_ioremap_prot()`, and `early_ioremap_range()`.
- Risks: early mappings consume space downward from `IOREMAP_TOP` with guard pages; mis-sizing or overlap is easy to get wrong. RAM-remap prevention is disabled in crash dump builds.
- Study notes: the noteworthy distinction is “before slab use early static VA space, after slab use generic vmalloc-backed ioremap”.
