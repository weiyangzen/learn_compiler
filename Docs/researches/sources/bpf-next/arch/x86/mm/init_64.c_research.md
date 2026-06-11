# Research: sources/bpf-next/arch/x86/mm/init_64.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/init_64.c`
- Purpose: 64-bit x86 page-table population, direct-map creation/modification, vmemmap population/removal, hotplug page-table teardown, global kernel mapping synchronization, and late read-only/NX hardening.
- Important symbols/config: macro wrappers `DEFINE_POPULATE`/`DEFINE_ENTRY`, `sync_global_pgds_*()`, `set_pte_vaddr*()`, `__init_extra_mapping()`, `cleanup_highmap()`, `phys_pte_init()/phys_pmd_init()/phys_pud_init()/phys_p4d_init()`, `kernel_physical_mapping_init()/change()`, hotplug removers like `remove_pagetable()`, and `preallocate_vmalloc_pages()`. Key config branches: 4-level vs 5-level paging, `CONFIG_MEMORY_HOTPLUG`, hugepage CPU features.
- Dependencies/integration/risks/study notes: integrates with `init_mm`, page-count accounting, E820 typing, vmemmap helpers, `/proc/kcore`, and hotplug add/remove flows. Main risk is safe reuse/splitting of existing huge mappings without violating TLB attribute/page-size rules; another is syncing top-level kernel entries into every process PGD. Study from `__kernel_physical_mapping_init()` outward, then the hotplug remove path.
