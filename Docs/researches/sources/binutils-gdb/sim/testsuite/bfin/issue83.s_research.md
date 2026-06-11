# Research: sources/binutils-gdb/sim/testsuite/bfin/issue83.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue83.s`
Purpose: shift edge-case regression for several boundary counts. It covers arithmetic right shift of `0x80000000`, left shift of `1` by 31, and variable right shift of `0x7fffffff`-like input by 31, checking condition bits individually each time. Integration role: ensure no bogus `AV*` flag setting at shift boundaries.
