# Research: sources/bpf-next/arch/powerpc/mm/ptdump/ptdump.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/ptdump.c`
Core kernel page-table dumping engine. It defines the generic `pg_state`, address markers, range filters, output helpers, flag dumping, W+X detection (`ptdump_check_wx()`), and callbacks that feed `ptdump_walk_pgd()` while coalescing adjacent entries with identical flags and level. `ptdump_init()` populates address markers, builds per-level complete masks from decoder tables, and optionally registers the `kernel_page_tables` debugfs file.

Dependencies are the per-architecture `pg_level[]` tables, `ptdump_walk_pgd()`, and virtual-address layout constants. Integration role is shared diagnostics and security checking across PPC MMU variants. Study note: unknown bits are preserved and printed because `build_pgtable_complete_mask()` subtracts only known masks from `current_flags`.
