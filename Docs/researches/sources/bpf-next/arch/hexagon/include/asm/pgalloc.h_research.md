# Research: sources/bpf-next/arch/hexagon/include/asm/pgalloc.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/pgalloc.h`
Purpose: page-table allocation/population hooks. Key items: `pgd_alloc()` clones `swapper_pg_dir`, stamps `mm->context.generation`, and stores physical `ptbase`; `pmd_populate()` and `pmd_populate_kernel()` encode second-level table pointers with `HEXAGON_L1_PTE_SIZE`; `__pte_free_tlb` delegates to generic page-table descriptor freeing. Dependencies/integration: relies on `__pgd_alloc`, `swapper_pg_dir`, `kmap_generation`, `current->active_mm`, `max_kernel_seg`, and Hexagon MMU encoding from `page.h`. Risks/study: kernel PMD population mutates generation state under `kmap_gen_lock` and mirrors the active MM explicitly, so correctness depends on switch-time synchronization.
