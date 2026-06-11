# Research: sources/bpf-next/arch/csky/mm/init.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/init.c`
Builds the kernel page tables and fixed mappings. It defines `swapper_pg_dir`, `invalid_pte_table`, and `kernel_pte_tables`, initializes PGDs to invalid PTE tables, maps lowmem PFNs with `PAGE_KERNEL`, sets page mask to 4K, builds fixmap ranges, and defines `protection_map` for VMA flags. Integration spans boot, highmem, fixmap, and all later MM operations; risk is that these tables and `va_pa_offset` assumptions are foundational to every virtual/physical translation.
