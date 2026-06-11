# Research: sources/binutils-gdb/sim/testsuite/aarch64/xtl.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/xtl.s`
Purpose: Exercises extending-long instructions `uxtl`/`uxtl2` and `sxtl`/`sxtl2`. Key items: `input` with positive and negative byte/halfword/word patterns, accumulation via `addv`, and scalar compares; depends on `testutils.inc`. Integration role: checks zero/sign extension from lower and upper halves of vectors. Risks/study notes: one `sxtl v1.4s` block appears to build `x4` but never compares it, so that subcase may be incomplete in the visible source.
