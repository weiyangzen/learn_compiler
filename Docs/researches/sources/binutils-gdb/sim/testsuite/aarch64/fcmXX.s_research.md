# Research: sources/binutils-gdb/sim/testsuite/aarch64/fcmXX.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fcmXX.s`
Purpose: tests scalar FP compare-with-zero instructions `fcmeq`, `fcmle`, `fcmlt`, `fcmge`, `fcmgt` for single and double precision.

Important symbols/configuration:
- Uses `fmov` to build `-1.0`, `0.0`, `1.0`.
- Reads boolean mask results from vector lanes and compares against `0` or `-1`.

Dependencies:
- Requires correct scalar-FP compare result encoding into SIMD register lanes.

Integration role:
- Covers FP compare-zero instruction family and result-mask conventions.

Risks:
- No NaN/infinity coverage.
- Only lane 0 is checked.

Study notes:
- Useful for distinguishing ordinary FP flags from compare-to-mask instructions that write vector results.
