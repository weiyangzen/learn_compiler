# Research: sources/bpf-next/mm/sparse-vmemmap.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/sparse-vmemmap.c`
- Purpose: builds and tears down the virtual memmap (`struct page` backing) for sparse memory, including normal RAM, `dev_pagemap` ranges, hugetlb vmemmap optimization, and memory hotplug subsection handling.
- Important symbols: `vmemmap_alloc_block*()` choose slab/bootmem/altmap backing; `vmemmap_pgd/p4d/pud/pmd/pte_populate()` instantiate page-table levels; `vmemmap_populate_range()` maps base pages; `vmemmap_populate_hugepages()` tries PMD-sized mappings via weak arch hooks `vmemmap_set_pmd()` / `vmemmap_check_pmd()`.
- Device/optimization paths: `vmem_altmap_*()` allocates memmap storage from device-managed PFNs; `vmemmap_populate_compound_pages()` reuses tail-page metadata for compound `ZONE_DEVICE` layouts; `vmemmap_populate_hvo()` / `vmemmap_wrprotect_hvo()` support hugetlb vmemmap dedup + later write-protect of mirrored tails.
- Hotplug integration: `__populate_section_memmap()` is the section-level entrypoint; under `CONFIG_MEMORY_HOTPLUG`, `section_activate()` / `section_deactivate()` manipulate subsection bitmaps, memmap backing, and `mem_section_usage`; `sparse_add_section()` / `sparse_remove_section()` wrap the public add/remove flow.
- Dependencies: page-table helpers from `init_mm`, `memmap_alloc()`, `sparse_buffer_alloc()`, `mem_section` metadata, `dev_pagemap`, `hugetlb_vmemmap_*()`, and boot-time vs runtime allocators.
- Risks/study notes: many paths assume alignment to `PAGES_PER_SUBSECTION` or `PAGE_SIZE`; `VMEMMAP_POPULATE_PAGEREF` must stay balanced with freeing paths; compound-section reuse assumes sequential population; early-section freeing vs reused `usage` maps is subtle and worth tracing with `SECTION_HAS_MEM_MAP` / `SECTION_IS_ONLINE`.
