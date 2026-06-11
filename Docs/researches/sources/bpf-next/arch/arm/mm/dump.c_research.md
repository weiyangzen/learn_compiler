# Research: sources/bpf-next/arch/arm/mm/dump.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/dump.c`
Purpose: page-table dump and W+X audit helper for ARM kernel mappings, exported through `debugfs` as `kernel_page_tables`. Important symbols/config: region markers `address_markers`, `prot_bits` tables for PTE/section decoding, recursive walkers `walk_pgd`..`walk_pte`, `ptdump_walk_pgd()`, `ptdump_check_wx()`, and init-time setup in `ptdump_initialize()`/`ptdump_init()`. Integration/risk/study notes: depends on ARM page-table format macros, domain decoding, and generic `ptdump_debugfs_register`; it is diagnostic-only, but subtle mask decoding mistakes would misreport permissions, especially across LPAE vs non-LPAE and folded page-table levels.
