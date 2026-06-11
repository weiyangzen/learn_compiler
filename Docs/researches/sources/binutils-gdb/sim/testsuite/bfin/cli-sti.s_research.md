# Research: sources/binutils-gdb/sim/testsuite/bfin/cli-sti.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cli-sti.s`
This operating-mode test checks interrupt masking semantics of `cli`/`sti`. First it proves that writing zero cannot mask levels `<= EVT4`, then it proves a broader mask (`0xff`) survives a `cli` round trip for higher levels. It integrates as a small CEC/MMR privilege smoke test.
