# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vreplvei.c

## Purpose
This file tests immediate-index vector element replication for LSX. It verifies that `__lsx_vreplvei_*` selects the lane encoded in the intrinsic immediate and broadcasts that lane value across the destination vector.

## Important APIs/data structures
- `__m128i` stores the input vector and expected/output vectors.
- Tested intrinsics are `__lsx_vreplvei_b`, `h`, `w`, and `d`.
- The immediate index is encoded directly in each call site, making this file sensitive to intrinsic argument constraints.
- `ASSERTEQ_64` is the result oracle.

## Control flow
The test is a linear list of cases. Each one populates a source vector, calls one immediate-index replication intrinsic with a literal index, and checks the full 128-bit broadcast result. Cases cover zero vectors, all-ones vectors, patterned data, low and high legal indexes, and values that reveal whether the selected subelement width is interpreted correctly.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- The standard LSX DejaGNU compile options

## Integration points
This file provides compile-time immediate coverage that `vreplve.c` cannot, because the index is encoded in the intrinsic argument. That matters for GCC's builtin argument checking and for instruction selection paths that require immediates.

## Risks
- Because the index is immediate, any out-of-range behavior is compile-contract-sensitive; the file only covers accepted literals and does not assert diagnostics for bad ones.
- The test relies on manual expected vectors, so lane-number misunderstandings would be expensive to detect.
- Runtime correctness is strong, but there is still no assembler-level confirmation of the exact instruction form chosen.

## Test/build signals
- Positive signal: wide coverage of `b`, `h`, `w`, and `d` immediate forms with varied indexes.
- Positive signal: includes edge-like indexes near the top of each lane range.
- Gap: no negative compile tests for invalid immediates.
