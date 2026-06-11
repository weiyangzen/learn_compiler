# Research: sources/binutils-gdb/gas/testsuite/gas/tic4x/opclasses.h

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/opclasses.h`
Purpose: macro library and operand-class specification used to generate TIC4x opcode tests. Important symbols/config: detailed comment table mapping symbolic operand classes to bit fields, then many macros (`A_CLASS`, `SC_CLASS`, `M_CLASS`, etc.) that emit representative instruction permutations under feature flags. Dependencies/integration: central dependency for `allopcodes.S`; effectively documents the assembler’s TIC operand taxonomy and parallel-instruction forms. Risks/study notes: dense and declarative; changes here can invalidate many generated expectations, so it is a key study file for understanding TIC4x test generation.
