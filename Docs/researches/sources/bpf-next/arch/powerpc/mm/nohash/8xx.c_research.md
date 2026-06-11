# Research: sources/bpf-next/arch/powerpc/mm/nohash/8xx.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/8xx.c`
Implements 8xx-specific early MMU setup for the nohash path. `v_block_mapped()`/`p_block_mapped()` expose reverse lookups for boot-time linear RAM and IMMR mappings; `__early_map_kernel_hugepage()` is the core mapper that builds PMD/PTE state for 16K, 512K, and 8M entries before slab is available. `mmu_mapin_ram_chunk()` chooses page sizes greedily by alignment, while `mmu_mapin_ram()`, `mmu_mark_initmem_nx()`, and `mmu_mark_rodata_ro()` drive executable vs non-executable remaps based on `strict_kernel_rwx_enabled()` and debug page allocation settings.

Dependencies are kernel early-MMU helpers such as `early_alloc_pgtable()`, `set_huge_pte_at()`, `flush_tlb_kernel_range()`, memblock limits, and linker symbols like `_etext`, `_sinittext`, `_einittext`. Integration-wise this is the 8xx implementation selected by `CONFIG_PPC_8xx`, and its block-mapped RAM size feeds later permission changes and TLB pinning. Risks: several helper calls ignore return values (`mmu_mapin_immr()`, `mmu_mapin_ram_chunk()` in `mmu_mapin_ram()`), 8M mappings overload adjacent PMDs, and `setup_initial_memory_limit()` hard-fails if RAM does not start at physical 0.
