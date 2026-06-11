# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/pgtable.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pgtable.h`
- Purpose: top-level 32-bit non-hash page-table geometry and generic PMD/swap encoding helpers.
- Important symbols/config: table-size/shift macros, vmalloc/ioremap layout, inclusion of platform PTE format headers, `pmd_*` helpers, and swap-entry encoding (`__swp_*`, `_PAGE_SWP_EXCLUSIVE`).
- Dependencies/integration: pulls in `pte-44x.h`, `pte-e500.h`, or `pte-8xx.h` based on platform; used by the shared non-hash page-table layer.
- Risks/study notes: virtual-space layout is architecture-owned here, not generic; swap encoding differs from 64-bit, so cross-arch assumptions are unsafe.
