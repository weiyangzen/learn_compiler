# Research: sources/binutils-gdb/sim/testsuite/example-synacor/testutils.inc

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/example-synacor/testutils.inc`
Harness macros for the example ISA: includes `isa.inc`, defines `pass`/`fail` output sequences via repeated `OUT`, and declares `_start`. Binary-tooling relevance is high because all tests depend on this macro layer to encode startup and verdict behavior.
