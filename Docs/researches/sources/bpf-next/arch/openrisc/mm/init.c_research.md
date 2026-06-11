# Research: sources/bpf-next/arch/openrisc/mm/init.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/mm/init.c`
- Purpose: early page-table construction, kernel RAM mapping, fixmap mapping, and protection map declaration.
- Important symbols: `map_ram`, `paging_init`, `__set_fixmap`, `protection_map`, `mem_init_done`.
- Dependencies/integration: depends on memblock, linker RO boundaries, `swapper_pg_dir`, TLB/cache ops, and self-modifies exception vectors at `0x900/0xa00`.
- Risks/study notes: hard-coded for two-level page tables and 8 KiB pages. Writing new TLB miss vectors directly into mapped text before final RO enforcement is a critical boot transition.
