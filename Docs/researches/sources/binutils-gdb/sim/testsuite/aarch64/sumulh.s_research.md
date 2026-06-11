# Research: sources/binutils-gdb/sim/testsuite/aarch64/sumulh.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/sumulh.s`
Purpose: Checks high-half 64x64 multiply instructions `smulh` and `umulh` on signed and unsigned corner cases. Key items: test cases `-2*2`, `(-1<<32)^2`, `-2*-2`, and `2*2`; constants are built with shifts and `movk`; dependency is `testutils.inc`. Integration role: validates high-product path and signedness handling in scalar integer execution. Risks/study notes: this is compact but high-value for corner-case arithmetic and sign interpretation.
