# Research: sources/bpf-next/arch/powerpc/mm/pgtable_32.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/pgtable_32.c`
32-bit page-table bootstrap and permission-tightening helpers. `early_ioremap_init()` seeds fixmap PMDs from a static early PTE array, `early_alloc_pgtable()`/`early_pte_alloc_kernel()` provide pre-slab allocators, `map_kernel_page()` inserts kernel mappings, and `mapin_ram()` walks memblock ranges to populate Linux page tables after architecture-specific block mappings are established. `mark_initmem_nx()` and `mark_rodata_ro()` coordinate with platform MMU hooks and fall back to `set_memory_*` when addresses are not block-mapped.

Dependencies include early ioremap/fixmap constants, `mmu_mapin_ram()`, `mmu_mark_initmem_nx()`, `mmu_mark_rodata_ro()`, and linker text markers. Integration role is the generic PPC32 page-table layer sitting above 8xx/e500/etc. Risks: it assumes architecture backends correctly return the already block-mapped base, and permission changes differ depending on whether a region is still covered by block mappings.
