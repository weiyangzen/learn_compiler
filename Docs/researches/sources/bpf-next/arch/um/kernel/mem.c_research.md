# Research: sources/bpf-next/arch/um/kernel/mem.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/mem.c`
- Purpose: core UML memory initialization and page-table support glue.
- Important symbols: `kasan_init()`, `swapper_pg_dir`, `kmalloc_ok`, `arch_mm_preinit()`, `mem_init()`, `pgd_alloc()`, `uml_kmalloc()`, `protection_map`, `mark_rodata_ro()`.
- Dependencies/integration: ties together KASAN, memblock, sbrk/brk-backed early memory, page-table allocation, and host memory protection via `os_protect_memory()`.
- Risks/study notes: `arch_mm_preinit()` remaps/frees the early-brk tail into normal memory and moves `uml_reserved`; that reserved-boundary transition is central to later DMA/export logic.
