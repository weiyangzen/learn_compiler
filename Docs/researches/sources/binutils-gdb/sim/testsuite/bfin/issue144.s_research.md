# Research: sources/binutils-gdb/sim/testsuite/bfin/issue144.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue144.s`
Purpose: verify that plain `R0 *= R0` does not leave garbage in accumulator `A0`. It tests `1 * 1` and then a mixed `0x7fffffff`/`-1`-style value, reading back `A0.w` and `A0.x` afterward and expecting zeros. Integration role: side-effect discipline between register multiply and accumulator state.
