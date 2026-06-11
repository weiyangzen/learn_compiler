# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it_bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it_bad.s`
Negative IT-block validation for forbidden instructions inside IT (`b`, `bl`, `blx`, `cbz`, `bx`, `tbb`, `cps`, `bkpt`, `setend`, nested `it`, barrier-like ops). Its role is to ensure IT restrictions are enforced at parse/encode time.
