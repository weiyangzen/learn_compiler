# Research: sources/binutils-gdb/gas/testsuite/gas/i386/secrel.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/secrel.s`
Exercises `.secrel32` and `@secrel32` expressions, addends, `.equ six,6`, and a `SECREL32` LEA form; it spans `.text`, `.data`, and `.rdata`; role is section-relative relocation support for both directives and inline expressions; risk is addend folding and section-local arithmetic.
