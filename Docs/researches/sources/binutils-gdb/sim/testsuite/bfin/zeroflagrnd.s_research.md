# Research: sources/binutils-gdb/sim/testsuite/bfin/zeroflagrnd.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/zeroflagrnd.s`
Checks flag behavior after rounding: `R0.L = R0 (RND)` on a crafted negative value should produce zero and set `AZ` only, leaving `AN`, `AV0`, `AV0S`, `AV1`, and `AV1S` clear. This is a compact ASTAT regression for round-to-zero flag semantics.
