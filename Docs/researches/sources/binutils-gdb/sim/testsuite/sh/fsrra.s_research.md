# Research: sources/binutils-gdb/sim/testsuite/sh/fsrra.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fsrra.s`
Purpose: tests reciprocal square root approximation instruction `fsrra` on `0`, `1`, and `4`. Important metadata again marks it stale (`# xerror: test hasn't been run in a long time`), and the test treats `1/sqrt(0)` as `+INF`. Risk/study: exact equality expectations may be optimistic for an approximation-style instruction, so simulator model precision matters.
