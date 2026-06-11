# Research: sources/bpf-next/include/asm-generic/pgtable-nopmd.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/pgtable-nopmd.h`
- Purpose: folded `pmd` layer for architectures without a real PMD level.
- Key symbols: `__PAGETABLE_PMD_FOLDED`, `pmd_t` wrapping `pud_t`, trivial `pud_*` checks, `pmd_offset()`, no-op/free stubs.
- Dependencies/integration: includes `pgtable-nopud.h`; composes hierarchical folding.
- Risks/study notes: same conceptual caveat as other folded layers: page-table walking code sees a level that does not physically exist.
