# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-5.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-5.s`
Variant where `bar#` is declared/defined before `foo# = bar#`, but text references still come first. It closes the permutation matrix for forward references plus aliasing around `@ltoffx` and `ld8.mov`. Risk is again relocation consistency under reordered declarations.
