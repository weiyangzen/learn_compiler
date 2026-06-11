# Research: sources/binutils-gdb/sim/testsuite/sh/flds.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/flds.s`
Purpose: tests transfer between `fr` and `fpul` using `flds`/`fsts`. Important symbols are the zero and one cases, both checked via `fcmp/eq` round trips. Risk: only scalar transfer semantics are covered, not exceptional FPSCR interactions.
