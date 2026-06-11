# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/astest.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/astest.s`
Purpose: expression and relocation test for PPC ELF. Symbols/config: data symbols `x/y/z`, equate `four`, text labels `foo/a/b`, many branch and `.long` expressions using symbol arithmetic and `@local`. Integration role: validates symbol subtraction, current-location expressions, branch operand forms, and `.type` metadata. Risks/study: a good compact study file for PPC expression semantics.
