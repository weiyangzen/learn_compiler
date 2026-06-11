# Research: sources/bpf-next/arch/x86/mm/dump_pagetables.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/dump_pagetables.c`
Purpose: core pagetable walker and formatter for debug and W+X audits. Important symbols: `pg_state`, `addr_marker`, `printk_prot()`, `note_page()`, `ptdump_walk_pgd_level_core()`, `ptdump_walk_pgd_level_debugfs()`, and `ptdump_walk_*checkwx()`. Dependencies/integration: hooks into generic `ptdump_walk_pgd()`, arch page-table flag definitions, PTI user-page-table conversion, and KASAN/EFI marker ranges initialized in `pt_dump_init()`. Risks: effective-permission computation across page-table levels is subtle and security-relevant for W+X reporting; marker tables differ significantly between 32-bit and 64-bit builds, so address-space interpretation is config-sensitive.
