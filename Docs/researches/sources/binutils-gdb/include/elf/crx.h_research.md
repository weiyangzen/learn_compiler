# Research: sources/binutils-gdb/include/elf/crx.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/crx.h`
Purpose: CRX relocation-number header. Important symbols are `R_CRX_REL*`, `R_CRX_REGREL*`, `R_CRX_ABS*`, numeric/immediate forms, and switch relocations. Dependencies/integration: only `elf/reloc-macros.h`; likely consumed by CRX BFD/backend relocation maps. Risks/study notes: there are no flags or attribute definitions here, so all target specificity exposed in this subset is encoded through relocation names and numbers.
