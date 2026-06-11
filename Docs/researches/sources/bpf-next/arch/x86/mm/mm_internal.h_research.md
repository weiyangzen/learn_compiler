# Research: sources/bpf-next/arch/x86/mm/mm_internal.h

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/mm_internal.h`
- Purpose: small internal x86-mm header exposing low-page allocators, early ioremap page-table setup, kernel physical mapping APIs, and a few shared globals/hooks.
- Important symbols/config: `alloc_low_pages()/alloc_low_page()`, `early_ioremap_page_table_range_init()`, `kernel_physical_mapping_init()/change()`, `after_bootmem`, `update_cache_mode_entry()`, `tlb_single_page_flush_ceiling`, and optional `x86_numa_init()`.
- Dependencies/integration/risks/study notes: this is the connective tissue between init, PAT, and NUMA code. The main study point is which helpers are early-boot-safe versus post-bootmem-safe.
