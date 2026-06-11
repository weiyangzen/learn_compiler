# Research: sources/binutils-gdb/gas/testsuite/gas/arm/cde-mve.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-mve.s`
Purpose: CDE vector/coproc instruction coverage for Q-register/MVE forms plus predicated `vptt`. Important symbols/config: `vcx1/2/3`, accumulator and `t` forms, `p0/p7`, q-regs, immediate boundaries. Dependencies: CDE+MVE parser and predicate-context handling. Integration role: validates vector-form encodings distinct from scalar forms. Risks/study: `vptt` context is part of legality surface.
