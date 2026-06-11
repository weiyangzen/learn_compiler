# Research: sources/binutils-gdb/sim/testsuite/sh/macl.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/macl.s`
Purpose: tests `mac.l` accumulation and post-increment addressing. Important symbols are priming `MACL/MACH` to `1` via `dmulu.l`, source arrays `four00/four12`, and pointer checks after `@r0+`/`@r1+`. Study note: it documents that `mac.l` accumulates into existing MAC state, not a fresh zero.
