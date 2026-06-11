# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/pte-e500.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/pte-e500.h`
- Purpose: Book3E/e500 PTE bit format shared by 32-bit and 64-bit non-hash code.
- Important symbols/config: architected `_PAGE_*` bits, derived Linux permission combinations, `PTE_RPN_SHIFT=24`, `_PAGE_BASE[_NC]`, plus helpers `pte_mkexec`, `pte_huge_size`, `pmd_leaf[_size]`, and `pud_leaf[_size]`.
- Dependencies/integration: included by both non-hash 32-bit e500 and non-hash 64-bit pgtable code, so it is a cross-width format definition.
- Risks/study notes: on PPC32, `_PTE_NONE_MASK` preserves upper bits; leaf detection on PPC64 uses sign checks on entry values, which is representation-sensitive.
