# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-t.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-t.s`
Purpose: exhaustive suffix-`.t` companion to `mips16-insn-e.s`, using the same instruction families but forcing the alternate compact-length form. Integration role is side-by-side coverage that `.t` and `.e` parsing/selection remain distinct; risk is the assembler treating the suffixes as synonyms or ignoring one of them.
