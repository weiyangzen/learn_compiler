# Research: sources/bpf-next/arch/mips/dec/prom/memory.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/memory.c`
Purpose: discovers memory either by PMAX probing or REX firmware bitmap parsing, then frees unused PROM memory later. Key symbols: `mem_err`, `pmax_setup_memory_region()`, `rex_setup_memory_region()`, `prom_meminit()`, `prom_free_prom_memory()`, `CHUNK_SIZE`. Dependencies/integration: PMAX path installs `genexcept_early` at `CKSEG0+0x80` and probes KSEG1 in 4MB increments; REX path uses `rex_getbitmap()` into a fixed temp area and feeds `memblock_add()`. Risks/study: PMAX probing is hardcoded and capped below 480MB; REX parsing only adds full page groups and uses a fixed scratch address `0x28000`.
