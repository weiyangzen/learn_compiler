# Research: sources/binutils-gdb/sim/testsuite/aarch64/addv.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/addv.s`
Purpose: tests AArch64 NEON `addv` horizontal-add across lanes for byte/halfword/word element sizes.

Important symbols/configuration:
- Static vector input data in `.data`.
- Verifies result by moving scalar from vector lane and comparing against precalculated sums.

Dependencies:
- Requires correct `adrp` + `#:lo12:` addressing, `ldr q0`, and lane extraction `mov x1, v1.d[0]`.

Integration role:
- Validates vector reduction semantics in the AArch64 simulator.

Risks:
- Only checks a single dataset; errors that preserve these totals could slip through.
- Mixes 8B/16B, 4H/8H, 4S cases but no signedness edge cases.

Study notes:
- Good quick check for whether horizontal reduction writes only the destination scalar lane as expected.
