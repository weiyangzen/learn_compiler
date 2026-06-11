# Research: sources/binutils-gdb/ld/testsuite/ld-or1k/gotha1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-or1k/gotha1.s`
OpenRISC GOTHA/PLT testcase: computes GOT base with `gotpchi/gotpclo`, loads object `x` through `gotha/got`, then calls `func` via `plt(func)`. Depends on `x` and `func` from `pltlib.s`. Study split GOT high-address sequences.
