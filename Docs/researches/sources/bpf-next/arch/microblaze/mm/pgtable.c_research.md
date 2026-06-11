# Research: sources/bpf-next/arch/microblaze/mm/pgtable.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/mm/pgtable.c`
Implements MicroBlaze page-table helpers and I/O mapping: `__ioremap`, `ioremap`, `iounmap`, `map_page`, `mapin_ram`, `iopa`, `pte_alloc_one_kernel`, and `__set_fixmap`.

Important behavior includes early-boot vs post-`mem_init_done` ioremap allocation, rejecting mappings over normal RAM, page-table walking via `get_pteptr()`, and constructing linear RAM mappings with executable/read-only distinctions based on `is_kernel_text()`. Dependencies span generic VM area allocation, architecture page-table macros, `memory_start`, `kernel_tlb`, and TLB invalidation via `_tlbie()`. Risks: the RAM remap exclusion check around `__bss_stop` looks suspiciously self-comparing, early ioremap space is manually carved from `ioremap_bot`, and `iounmap()` only frees a subset of mapped addresses.
