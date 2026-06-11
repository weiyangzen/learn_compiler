# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/vle-reloc.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/vle-reloc.s`
Purpose: VLE relocation-function coverage. Symbols/config: VLE branches plus `e_or2i/e_and2i./e_lis/...` using `@l/@h/@ha` and `@sdarel` combinations. Integration role: checks relocation parsing in VLE-specific immediate instructions. Risks/study: strong reference for how SDA relocs compose with high/low extractors.
