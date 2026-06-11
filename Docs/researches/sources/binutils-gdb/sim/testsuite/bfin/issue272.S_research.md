# Research: sources/binutils-gdb/sim/testsuite/bfin/issue272.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue272.S`
This regression ensures `RND12` large negative results do not spuriously set `AV0`. The subtraction into `R2.H` must yield `0x80000000`, and `ASTAT` must show `(_VS|_V|_V_COPY|_AN)` only. Integration role: bug-fix coverage for overflow-vs-negative flag interaction.
