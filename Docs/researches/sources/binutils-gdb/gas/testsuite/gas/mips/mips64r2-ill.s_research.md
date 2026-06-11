# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips64r2-ill.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips64r2-ill.s`
Negative test for `dext*` and `dins*` macro/instruction position/size constraints across `dext`, `dextm`, `dextu`, `dins`, `dinsm`, and `dinsu`. This is an important validator suite because the legality rules depend jointly on position, size, and which concrete opcode the macro should resolve to.
