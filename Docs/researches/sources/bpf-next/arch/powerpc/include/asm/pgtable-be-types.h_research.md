# Research: sources/bpf-next/arch/powerpc/include/asm/pgtable-be-types.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pgtable-be-types.h`
- Purpose: big-endian page-table entry types for PPC64 Book3S-style builds.
- Important symbols/config: BE-wrapped `pte_t/pmd_t/pud_t/pgd_t`, conversion helpers `__pte`, `pte_val`, raw accessors, `pgprot_t`, `real_pte_t`, and atomic exchange helpers `pte_xchg/pmd_xchg`.
- Dependencies/integration: underpins page-table representation where entries are stored big-endian in memory but manipulated as CPU-endian values in code.
- Risks/study notes: the raw-vs-cpu-endian split is critical; atomic cmpxchg paths operate on raw stored values, so any direct field access would be wrong.
