# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/altivec_xcoff.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/altivec_xcoff.s`
Purpose: AltiVec syntax under XCOFF. Symbols/config: `#as: -mppc -maltivec`, `.csect .text[PR]`, function descriptor csect `main[DS]`. Integration role: ensures AltiVec instructions assemble correctly in XCOFF/csect mode. Risks/study: same opcodes as ELF tests, but object-format directives differ.
