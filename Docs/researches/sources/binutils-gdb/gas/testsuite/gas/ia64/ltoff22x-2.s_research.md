# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-2.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-2.s`
Tests `@ltoffx(foo#)` plus `ld8.mov ... , foo#` when `foo#` is globally aliased to `bar#` before `bar` is defined. The sequencing of `.global`, alias assignment, `.data`, and later text references makes symbol resolution order the core dependency. Study note: this is one of several permutations exploring when alias resolution happens relative to relocation generation.
