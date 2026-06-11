# Research: sources/binutils-gdb/sim/testsuite/aarch64/fcvtz.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fcvtz.s`
Purpose: tests FP-to-integer conversions rounding toward zero: signed/unsigned, 32/64-bit, single/double inputs.

Important symbols/configuration:
- Stores raw float/double encodings for boundary-ish values: `-1.5`, max/min signed, max unsigned-representable patterns.
- Verifies results with integer compares for `fcvtzs` and `fcvtzu`.

Dependencies:
- Requires correct rounding-toward-zero and range-edge handling across widths.

Integration role:
- Important regression for FP conversion corner cases in the AArch64 simulator.

Risks:
- No explicit exception/invalid-conversion checks.
- Boundary constants rely on exact encoded inputs being what comments intend.

Study notes:
- This is one of the stronger AArch64 tests here because it covers multiple widths and signedness combinations.
