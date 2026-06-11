# Research: sources/binutils-gdb/sim/testsuite/sh/fneg.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fneg.s`
Purpose: checks floating negation for `0.0`, `1.0`, and double-negation identity in single and double precision. Important structure builds `-1.0` via arithmetic for comparison instead of raw bit constants. Risk: no NaN or signed-zero distinction coverage.
