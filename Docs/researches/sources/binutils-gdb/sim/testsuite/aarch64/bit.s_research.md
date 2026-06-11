# Research: sources/binutils-gdb/sim/testsuite/aarch64/bit.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/bit.s`
Purpose: tests AArch64 vector bitwise select/manipulation ops `bif`, `bit`, `bsl`, and `eor`.

Important symbols/configuration:
- Three static vectors: `inputa`, `inputb`, `mask`.
- Uses `addv` after each transform to compress vector result into a simple scalar oracle.

Dependencies:
- Depends on correct semantics for vector-lane widths `.8b` and `.16b`.

Integration role:
- Regression coverage for NEON per-bit selection logic.

Risks:
- Sum-based oracle is compact but can miss some bit-placement bugs if totals collide.
- No direct lane-by-lane verification.

Study notes:
- `bif`, `bit`, and `bsl` are easy to confuse; this test distinguishes them by expected totals.
