# Research: sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-3.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-3.s`
Purpose: backward-branch warning coverage for branch expansion under `-N`. The `.space 32768,0` forces `ba start` out of short range, exercising reverse-distance relaxation and warning emission. Integration role: complements forward/external cases.
