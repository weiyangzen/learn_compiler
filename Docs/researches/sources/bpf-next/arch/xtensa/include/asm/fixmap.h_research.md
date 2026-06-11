# Research: sources/bpf-next/arch/xtensa/include/asm/fixmap.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/fixmap.h`
Purpose: Xtensa fixed-mapping definitions for highmem builds.
Key pieces: `FIX_KMAP_BEGIN/END`, `FIXADDR_*`, PMD-aligned fixmap window sized for `KM_MAX_IDX * NR_CPUS * DCACHE_N_COLORS`.
Integration/risk/study: cache-coloring directly shapes fixed-map sizing, which is unusual versus simpler architectures.
