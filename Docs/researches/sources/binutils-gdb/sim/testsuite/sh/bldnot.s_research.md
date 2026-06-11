# Research: sources/binutils-gdb/sim/testsuite/sh/bldnot.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/bldnot.s`
Purpose: same pattern as `bld.s`, but for inverted-bit load `bldnot`. Key coverage is T-bit inversion across all byte positions in memory. Risk is low breadth beyond flag semantics; there is no mixed addressing or data mutation path.
