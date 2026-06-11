# Research: sources/binutils-gdb/sim/testsuite/bfin/abs-3.S

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/abs-3.S`
Purpose: ABS zero-case flag regression. Key items: input zero, expected result zero, and explicit checks that `AZ` is set while `AN/V/V_COPY` are clear and other bits are preserved. Integration role: corner-case flag semantics for ABS. Risks/study notes: minimal but exact.
