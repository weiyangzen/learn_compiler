# Research: sources/binutils-gdb/gas/testsuite/gas/arm/push-pop.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/push-pop.s`
Straight-line `push`/`pop` coverage over singleton, multi-register, and high-register (`r9`) register lists. It exists to verify register-list parsing and encoding symmetry for stack aliases; main risk is accidental acceptance/rejection changes for high-register forms.
