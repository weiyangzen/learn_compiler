# Research: sources/bpf-next/arch/s390/mm/pageattr.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/pageattr.c`
- Purpose: change kernel page attributes and split large direct-map entries as needed for RO/RW/X/NX/invalidate/default transitions.
- Important symbols: `pgt_set()` chooses `crdte` or `cspg`; walkers `walk_pte_level()/walk_pmd_level()/walk_pud_level()`; split helpers `split_pmd_page()` and `split_pud_page()`; public entry `__set_memory()`.
- Dependencies/config: depends on EDAT facilities, direct-map accounting (`direct_pages_count`), `cpa_mutex`, `vmem_*` allocators, and debug pagealloc/KFENCE paths.
- Integration role: architecture backend for set_memory APIs, rodata hardening, debug page poisoning, and page-table dump locking.
- Risks: alias updates only propagate RO/RW changes into vmalloc aliases, intentionally not X/NX. Splitting huge direct-map entries changes global direct-map accounting and increases fragmentation.
- Study notes: `SET_MEMORY_4K` forces splitting but performs no PTE permission change itself. `kernel_page_present()` uses `lra` to test direct accessibility without walking software tables.
