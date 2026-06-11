# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-1.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-1.s`
Minimal relocation test for `@ltoffx(foo#)` used in `addl r3 = ... , gp`, padded with nops. There is no definition of `foo#` here, so the test is specifically about emitting the relocation from an unresolved external reference. Risk is narrow and linker/relocation-table focused.
