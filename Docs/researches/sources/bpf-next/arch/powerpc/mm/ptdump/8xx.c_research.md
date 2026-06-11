# Research: sources/bpf-next/arch/powerpc/mm/ptdump/8xx.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/8xx.c`
Defines ptdump flag decoding tables for 8xx page tables. `flag_array` maps 8xx-specific permission, huge-page, cache, and state bits into printable labels, and `pg_level[]` assigns that decoding uniformly across PGD/P4D/PUD/PMD/PTE levels.

Dependencies are only ptdump core types and 8xx page bit definitions. Integration role is diagnostic formatting for `kernel_page_tables` output on `CONFIG_PPC_8xx`; study note: the “huge” bit source changes with `CONFIG_PPC_16K_PAGES`.
