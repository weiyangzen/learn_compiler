# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-3.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/ltoff22x-3.s`
Same relocation/alias theme as `ltoff22x-2.s`, but with `bar#` defined before `foo# = bar#`. Its purpose is to ensure relocation behavior is stable across declaration order. Risk is order-dependent symbol bookkeeping.
