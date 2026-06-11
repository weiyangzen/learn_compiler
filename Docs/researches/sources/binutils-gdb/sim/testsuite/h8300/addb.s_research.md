# Research: sources/binutils-gdb/sim/testsuite/h8300/addb.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/addb.s`
Very broad H8 `add.b` conformance test across immediate, register, indirect, auto-inc/dec, displacement, and absolute modes, with CPU-family conditionals and explicit opcode comments. It depends heavily on `testutils.inc` macros like `set_grs_a5a5` and flag testers; study note: it is both semantic and encoding coverage, and some cases are `h8sx`-only.
