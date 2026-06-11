# Research: sources/binutils-gdb/sim/testsuite/aarch64/sumov.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/sumov.s`
Purpose: Verifies `smov` and `umov` transfers from SIMD lanes into general registers with sign and zero extension. Key items: mixed positive/negative byte/halfword/word data in `input`, lane moves into `w`/`x` registers, explicit constant synthesis via `movk`, and comparisons; depends on `testutils.inc`. Integration role: covers ABI-relevant scalar extraction semantics from AdvSIMD. Risks/study notes: good reference for lane indexing and extension behavior; failures here likely isolate extraction rather than vector arithmetic.
