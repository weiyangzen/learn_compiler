# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/test1xcoff.asm

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/test1xcoff.asm`
Purpose: m4 template generating XCOFF32/64 symbol/TOC/csect tests. Symbols/config: conditional `WORD`/`LDW`, `.toc`, `.csect` switching, `reference_*` labeled routines, symbol subtraction, `la`, and default RW csect references. Integration role: source for generated XCOFF fixtures testing csect-relative and TOC-based addressing. Risks/study: important for understanding XCOFF-specific symbol model.
