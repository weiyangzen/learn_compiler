# Research: sources/binutils-gdb/ld/testsuite/ld-s390/got-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/got-1.s`
Purpose: small s390 GOT/PLT reference test. `func` loads `foo@GOTENT` with `lgrl` and calls `bar@PLT` with `brasl`; `.note.GNU-stack` suppresses executable-stack noise. Integration role: exercises GOT entry addressing plus PLT call relocation in one function. Risk: depends on z/Architecture relocation selection.
