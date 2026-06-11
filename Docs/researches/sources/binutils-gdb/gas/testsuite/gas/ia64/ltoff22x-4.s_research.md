# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-4.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-4.s`
Moves both `@ltoffx(foo#)` and `ld8.mov ... , foo#` before the later `foo# = bar#` alias and `bar` definition. This specifically probes forward alias resolution in relocation emission. Study note: compare with `-2` and `-3` to see all major definition-order permutations.
