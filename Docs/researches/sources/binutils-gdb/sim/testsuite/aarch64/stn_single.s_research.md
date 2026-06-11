# Research: sources/binutils-gdb/sim/testsuite/aarch64/stn_single.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/stn_single.s`
Purpose: Tests single-lane structured stores `st1`/`st2`/`st3`/`st4` with different lane sizes and post-index forms. Key items: two 128-bit input blocks loaded into `q0`-`q3`, stores from specific lane indices like `{v0.b}[0]` and `{v0.s,v1.s,v2.s}[3]`, then reload and `addv`/compare checks; dependency is `testutils.inc`. Integration role: verifies lane extraction and memory layout for scalar-lane store instructions. Risks/study notes: as in `stn_multiple.s`, aggregate-based checks compress information, so study lane ordering carefully when debugging.
