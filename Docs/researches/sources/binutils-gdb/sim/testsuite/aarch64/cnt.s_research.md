# Research: sources/binutils-gdb/sim/testsuite/aarch64/cnt.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/cnt.s`
Purpose: tests AArch64 NEON `cnt` popcount per byte.

Important symbols/configuration:
- One 128-bit input vector.
- Uses `addv` to verify total bit counts for `.8b` and `.16b` interpretations.

Dependencies:
- Requires correct per-byte popcount and lane count handling.

Integration role:
- Simple regression for vector population-count implementation.

Risks:
- Aggregate-only check may miss lane-order bugs.
- Only one dataset.

Study notes:
- Fast sanity test for NEON integer data-path correctness.
