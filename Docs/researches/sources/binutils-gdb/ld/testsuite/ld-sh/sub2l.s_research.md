# Research: sources/binutils-gdb/ld/testsuite/ld-sh/sub2l.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/sub2l.s`
SH test for “subtraction of two symbols” with little-endian mode and cross-section symbol arithmetic. It defines text labels `f`, `f2`, `ff`, `L`, then emits `.long f-L`, `.long f2-L`, `.long f2`, `.long L`, `.long ff+4`; this stresses linker evaluation of same-/cross-section differences and absolute values. Integration is relocation/arithmetic correctness. Risk/study: symbol differences may become absolute only under specific section relationships, so this is a classic linker-expression case.
