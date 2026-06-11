# Research: sources/bpf-next/arch/mips/fw/arc/memory.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/memory.c`
Purpose: parses ARC/ARCS memory descriptors into Linux memblock state and later frees firmware temporary regions. Key symbols: `ArcGetMemoryDescriptor()`, `prom_memtype_classify()`, `prom_meminit()`, `prom_free_prom_memory()`, `prom_mem_base/size[]`. Dependencies/integration: classifies descriptor types differently for ARCS vs ARC, reserves permanent/temp firmware areas, and stores temp ranges for later `free_init_pages()`. Risks/study: ignores mirrored RAM below `PHYS_OFFSET`; hard caps tracked temporary regions at 5.
