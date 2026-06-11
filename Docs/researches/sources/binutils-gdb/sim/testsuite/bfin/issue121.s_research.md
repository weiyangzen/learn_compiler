# Research: sources/binutils-gdb/sim/testsuite/bfin/issue121.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue121.s`
Purpose: prove `RND12` can produce zero without setting overflow bits. The operands `32767` and `-32768` are combined with `R0.L = R0 + R1 (RND12)`, and the file checks `AZ == 1` with all `AV*` bits clear. It is a pure flag regression.
