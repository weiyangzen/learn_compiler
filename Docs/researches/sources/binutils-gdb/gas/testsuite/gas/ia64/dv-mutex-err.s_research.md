# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-mutex-err.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-mutex-err.s`
Negative mutex-relation DV test showing cases where `.pred.rel.mutex p1, p2` should not suppress hazards because later compares do not preserve the required relation. `start` anchors setup, then several compare/predicate variants feed the same `mov r4` pair; integration is with predicate mutex tracking in the hazard analyzer. Risk is high specificity: the exact compare forms matter.
