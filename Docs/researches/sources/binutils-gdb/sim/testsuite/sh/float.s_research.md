# Research: sources/binutils-gdb/sim/testsuite/sh/float.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/float.s`
Purpose: validates integer-to-float conversion with `float` for positive and negative values in single and double precision. Important symbols are `fpul` as source, arithmetic construction of expected `3.0`/`-3.0`, and repeated precision-mode toggles. Study note: this is a good reference for signed integer conversion semantics rather than rounding edge cases.
