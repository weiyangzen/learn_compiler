# Research: sources/bpf-next/arch/powerpc/mm/ioremap.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/ioremap.c`
- Purpose: common front-end wrappers for `ioremap*()` variants and page-by-page early kernel mapping helper.
- Important symbols/config: `ioremap()`, `ioremap_wc()`, `ioremap_coherent()`, `ioremap_prot()`, `early_ioremap_range()`, exported `ioremap_bot`.
- Dependencies/integration: feeds architecture-specific `__ioremap_caller()` implementations, normalizes prot handling, and uses `map_kernel_page()` during early boot.
- Risks/study notes: thin wrapper layer; the real policy split is in `ioremap_32.c` vs `ioremap_64.c`.
