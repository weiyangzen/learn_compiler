# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-unextended-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-unextended-1.s`
Purpose: tests `.set noautoextend` behavior for plain MIPS16 branches without explicit `.t` suffixes. Important symbols are `foo` and unresolved `baz`; risk is the assembler auto-extending when it should preserve the unextended form or reject it.
