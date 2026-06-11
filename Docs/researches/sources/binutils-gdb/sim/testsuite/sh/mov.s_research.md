# Research: sources/binutils-gdb/sim/testsuite/sh/mov.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/mov.s`
Purpose: validates SH `mov.b/w/l` with disp12 addressing in both load and store directions. Important symbols are `_lsrc/_wsrc/_bsrc` and corresponding destination storage, plus the repeated construction of `base-444` to exercise `@(444,r1)`. Risk: only positive displacement and one value pattern per width are checked.
