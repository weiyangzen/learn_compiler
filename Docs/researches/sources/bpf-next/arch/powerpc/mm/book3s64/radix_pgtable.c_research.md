# Research: sources/bpf-next/arch/powerpc/mm/book3s64/radix_pgtable.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/radix_pgtable.c`
- Purpose: boot/runtime page-table construction and teardown for Book3S-64 radix MMU, including linear map creation, early MMU bring-up, strict RWX adjustments, vmemmap population, memory hotplug helpers, KFENCE pool mapping, and THP/hugetlb page-table helpers.
- Important symbols/config: `early_alloc_pgtable()`, `__map_kernel_page()`, `create_physical_mapping()`, `radix_init_pgtable()`, `radix__early_init_mmu()`, `radix__vmemmap_populate()`, `remove_pagetable()`, `radix__ptep_set_access_flags()`. Major feature gates are `CONFIG_STRICT_KERNEL_RWX`, `CONFIG_KFENCE`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: drives `init_mm` kernel mappings, consumes `memblock`, device tree page-size encodings, CPU feature flags, and TLB flush helpers from radix TLB code. It also feeds page-size accounting via `update_page_count()` and installs process/partition tables for bare-metal radix.
- Risks: early/late allocation paths must remain equivalent; large-page decisions depend on alignment, `memory_block_size`, and RWX boundaries; several paths reinterpret upper-level entries as `pte_t *`, so leaf/non-leaf detection must stay exact. POWER9 coprocessor permission-relaxation quirks are handled here and can regress silently if TLB rules change.
- Study notes: follow boot flow from `radix__early_init_devtree()` to `radix__early_init_mmu()`, then inspect hotplug/vmemmap removal paths separately; they are effectively a second subsystem layered on the same page-table primitives.
