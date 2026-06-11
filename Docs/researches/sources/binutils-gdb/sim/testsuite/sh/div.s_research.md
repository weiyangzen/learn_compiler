# Research: sources/binutils-gdb/sim/testsuite/sh/div.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/div.s`
Purpose: exercises SH `divs` and `divu`, including divide-by-zero and signed overflow. Important symbols are the staged labels (`divs_1`, `divs_0`, `divs_o`, etc.), `movi20`/`shad` setup for `0x80000000`, and exact quotient expectations. Risk/study: this file documents simulator policy for exceptional arithmetic (`0x7fffffff`/`0xffffffff` saturation-style results) rather than traps.
