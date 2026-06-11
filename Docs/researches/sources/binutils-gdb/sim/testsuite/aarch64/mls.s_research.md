# Research: sources/binutils-gdb/sim/testsuite/aarch64/mls.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/mls.s`
Purpose: Companion test for vector multiply-subtract `mls` over the same element widths as `mla.s`. Key items: `m8b`..`m4s` golden data, `movi v1,#1`, `mls v1,...`, and scalarized compares from `v1.d[]`; depends on `testutils.inc`. Integration role: validates subtractive arithmetic path in AdvSIMD execution. Risks/study notes: like `mla.s`, failures are only localized by width block, not by individual lane.
