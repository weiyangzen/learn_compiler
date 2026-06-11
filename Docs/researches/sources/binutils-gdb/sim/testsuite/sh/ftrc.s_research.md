# Research: sources/binutils-gdb/sim/testsuite/sh/ftrc.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/ftrc.s`
Purpose: validates float-to-integer truncation for positive and negative fractional inputs in single and double precision. Important symbols are manually constructed `±1.5` values and `fpul` result extraction into GPRs. Study note: this is specifically truncation-toward-zero coverage, not rounding.
