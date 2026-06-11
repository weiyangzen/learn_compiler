# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addend.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-addend.s`
Tests GOT relocation addends in long mode via `foo@GOT + 4`, including Intel `offset foo@got + 4`; role is addend handling on GOT references across syntaxes; risk is assembler folding away or misclassifying the addend.
