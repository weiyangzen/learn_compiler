# Research: sources/bpf-next/mm/kasan/init.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/init.c`
Builds and tears down early KASAN shadow page tables. It uses a single `kasan_early_shadow_page` and static early page-table arrays as bootstrap mappings, allocates real intermediate tables as needed, populates shadow coverage with read-only zero-shadow mappings, and can later remove those placeholder mappings.

Important functions are `kasan_populate_early_shadow()`, `kasan_add_zero_shadow()`, `kasan_remove_zero_shadow()`, plus the level-specific `zero_*_populate()` and `kasan_remove_*_table()` helpers. Dependencies are `init_mm`, kernel page-table alloc/populate primitives, memblock early allocation, and address translation macros from `kasan.h`.

Integration role is early boot infrastructure for generic/SW-tag shadow-backed modes and for later zero-shadow coverage of regions KASAN allows but does not fully manage. Risks are page-table-level correctness and alignment: this code assumes exact shadow-region granularity and must not accidentally free non-early tables.
