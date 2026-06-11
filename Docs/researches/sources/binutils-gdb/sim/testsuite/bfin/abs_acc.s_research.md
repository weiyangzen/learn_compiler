# Research: sources/binutils-gdb/sim/testsuite/bfin/abs_acc.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/abs_acc.s`
Purpose: Regression for accumulator ABS side effects on `AV0/AV1`, plus a note about `AN` behavior. Key items: repeated `A0=abs A0`, `A1=abs A1`, dual-issue ABS, and many explicit `cc = flag` reads. Integration role: status-flag validation for accumulator ABS, separate from scalar ABS tests. Risks/study notes: comments indicate known behavioral quirks (“ACP 5.7”, “ACP 5.8”), making this historically motivated.
