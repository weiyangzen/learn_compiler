# Research: sources/binutils-gdb/sim/testsuite/sh/mulr.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/mulr.s`
Purpose: tests `mulr` with positive, negative, large, and overflowing operands. Important cases include `46340*46340` and `0x7ffff*0x7ffff`, with explicit result expectations in `r1`. Integration role is integer multiply correctness across sign and overflow behavior.
