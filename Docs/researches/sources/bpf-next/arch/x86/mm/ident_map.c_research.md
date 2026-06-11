# Research: sources/bpf-next/arch/x86/mm/ident_map.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/ident_map.c`
Purpose: builds and frees identity-mapped page tables for arbitrary physical ranges, shared by compressed and regular kernel code. Important symbols: `kernel_ident_mapping_init()`, `kernel_ident_mapping_free()`, and recursive helpers `ident_p4d_init/pud_init/pmd_init` plus `free_*`. Dependencies/integration: driven by `struct x86_mapping_info` callbacks for page allocation/freeing and flags like `direct_gbpages`, `page_flag`, `kernpg_flag`, `offset`; uses `_PAGE_NOPTISHADOW` when creating upper-level entries. Risks: this code must honor folded vs 5-level paging and avoid overwriting existing mappings; page-size choice at PUD level is conditional and alignment-sensitive, so mistakes can create incorrect boot mappings.
