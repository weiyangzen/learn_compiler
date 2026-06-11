# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/range.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/range.s`
Purpose: signed 16-bit displacement range test for 32-bit load syntax. Symbols/config: `lbz` at `-32768`, `-1`, `2`, `32767`, and out-of-range `32768/-32769`. Integration role: checks lower/upper bounds and diagnostics. Risks/study: classic exact-boundary fixture.
