# Research: sources/binutils-gdb/gas/testsuite/gas/arm/strex-bad-t.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/strex-bad-t.s`
Negative Thumb test for `strexh` and `strexb`, covering illegal immediates, writeback, register offsets, same-register hazards, negative offsets, and forbidden `sp`/`pc` destinations or operands. The file targets strict address-mode and register-class validation for exclusive stores.
