# Research: sources/binutils-gdb/sim/testsuite/bfin/byteop16m.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/byteop16m.s`
Purpose: Exhaustive test table for `BYTEOP16M` with and without `(R)` rounding/rotation mode. Key items: macros `check_it` and `test_byteop16m`, source registers `R1:0` and `R3:2`, and many expected result pairs keyed by `I0/I1` selectors. Integration role: executable spec for this byte-operation instruction’s lane-selection matrix. Risks/study notes: very valuable lookup-style reference; failures localize cleanly by selector pair.
