# Research: sources/binutils-gdb/sim/testsuite/aarch64/xtn.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/xtn.s`
Purpose: Tests narrowing extraction `xtn` and `xtn2` from larger element sizes into packed narrower vectors. Key items: `input`/`input2`, golden outputs `x16b`, `x8h`, `x4s`, and compares via `v2.d[]`; dependency is `testutils.inc`. Integration role: validates truncation and lower/upper-half packing behavior in AdvSIMD. Risks/study notes: expected vectors are explicit, making this a good study file for narrowing data layout.
