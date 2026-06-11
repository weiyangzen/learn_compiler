# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/pte-8xx.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pte-8xx.h`
- Purpose: 8xx-specific PTE/PMD encoding and update logic, including replicated cells for larger mappings.
- Important symbols/config: `_PAGE_*`/`_PMD_*` definitions, read/write helpers, `pte_mkhuge`, specialized `pte_update`, `__pte_leaf_size`, and helpers for 8M/512K/16K multi-cell mappings.
- Dependencies/integration: deeply coupled to `mmu-8xx.h`, hugepage code, and TLB flush paths. It overrides several generic non-hash helpers with 8xx-specific semantics.
- Risks/study notes: this is one of the trickiest headers in the set; a single logical PTE may span many physical table cells, and updates may need to touch two PMD-sized halves for 8M mappings.
