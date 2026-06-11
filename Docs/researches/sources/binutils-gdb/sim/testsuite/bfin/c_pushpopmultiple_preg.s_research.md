# Research: sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_preg.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_pushpopmultiple_preg.s`
Purpose: validates grouped push/pop for pointer registers `P5:1` through `P5:5`. It relies on `testutils.inc`, initializes only pointer registers, then restores them after clearing, so it isolates pointer-stack behavior from data-register effects. Risk/study note: only `P1..P5` are covered here, so this is narrower than the mixed tests and is best read as a focused pointer-register stack-format check.
