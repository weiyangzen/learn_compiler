# Research: sources/binutils-gdb/sim/testsuite/sh/fmov.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fmov.s`
Purpose: broad SH floating move test matrix across `fr`, `dr`, `xd`, direct register copies, memory transfers, pre-decrement, post-increment, and indexed forms. Important symbols are the local `init` macro, repeated `sz_32`/`sz_64` and precision toggles, and several `FIXME` comments including use of a “reserved memory location” at `0x2800`. Risk: high coverage, but some addressing-mode cases are still explicitly untested.
