# Research: sources/binutils-gdb/sim/testsuite/sh/fdiv.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fdiv.s`
Purpose: tests floating division in single and double precision, including divide-by-zero producing `+INF`. Important symbols are exact hex assertion `0x7f800000` for single infinity and the `(1/2)+(1/2)=1` construction. Risk/study: NaN, negative infinity, and denormal behavior are not exercised.
