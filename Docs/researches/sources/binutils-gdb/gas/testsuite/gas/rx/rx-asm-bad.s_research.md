# Research: sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-bad.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-bad.s`
Purpose: negative-ish/directive coverage file for RX-specific pseudo-ops and assembler control features. Symbols/config: many RX directives (`.ID`, `.INITSCT`, `.CALL`, `.FB`, `.SB`, `.RVECTOR`, `.BTEQU`, `.INSTR`, `.ASSERT`, `.LIST`, `.PAGE`, `.VER`, `.END`) plus one trailing line intended to be emitted/not assembled after `.END`. Dependencies/integration: stresses directive parser, symbol-definition syntax, and end-of-assembly behavior. Risks/study: high semantic density; comments are sparse, so expected diagnostics/output matter a lot.
