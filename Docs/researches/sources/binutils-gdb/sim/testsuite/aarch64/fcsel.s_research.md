# Research: sources/binutils-gdb/sim/testsuite/aarch64/fcsel.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fcsel.s`
Purpose: tests AArch64 scalar FP conditional select `fcsel` for `eq`, `ne`, `lt`, `gt` in single and double precision.

Important symbols/configuration:
- Prepares source values `1.0`, `2.0`, `-1.0`.
- Uses preceding `fcmp` to establish flags, then verifies selected result with another compare.

Dependencies:
- Requires both FP compare flags and FP conditional-select datapath to be correct.

Integration role:
- Cross-checks flag production and FP conditional consumption.

Risks:
- Small case matrix; does not touch unordered conditions or NaNs.

Study notes:
- Compact end-to-end test for FP condition-code plumbing.
