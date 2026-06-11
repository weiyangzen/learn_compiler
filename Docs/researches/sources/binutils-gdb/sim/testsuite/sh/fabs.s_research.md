# Research: sources/binutils-gdb/sim/testsuite/sh/fabs.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fabs.s`
Purpose: checks `fabs` in both single and double precision. Important symbols are `single_prec`, `double_prec`, bank-sensitive FPR setup, and integer-style float assertions via harness macros. Risk: narrow numeric set (`0`, `±1`), but good coverage of mode switching and `dr` register handling.
