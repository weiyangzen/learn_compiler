# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfclass_s.c

## Purpose
This file validates the single-precision floating classification intrinsic `__lsx_vfclass_s`. It checks that each 32-bit lane is mapped to the expected classification bitmask.

## Important APIs/Data Structures
- `__lsx_vfclass_s` is the tested intrinsic.
- Inputs live in `__m128`, while outputs are read as `__m128i`.
- `ASSERTEQ_64` is sufficient because the four 32-bit classification results are packed into a 128-bit vector represented as two 64-bit chunks.

## Control Flow
- `main` runs a short series of cases with explicit 32-bit payloads.
- Cases include zeros, values near `0x7fff8000`, repeated negative patterns like `0xfe02fe02`, and ordinary finite payloads.
- Each case computes classification once and checks the packed integer mask vector.

## Dependencies
- Uses `lsxintrin.h` and `../simd_correctness_check.h`.
- Compiled with `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Complements the double-precision classification test so both float widths are covered in the LSX runtime suite.
- Useful for maintaining correct lowering of classification-related operations over vector float data.

## Risks
- Packed 32-bit classification outputs inside a 64-bit comparison macro can be less intuitive to inspect than explicit per-lane assertions.
- Inline comments or symbolic class names are absent, so expected masks are opaque without external class mapping knowledge.

## Test/Build Signals
- Requires LSX-enabled compilation.
- Runtime signal is success of all `ASSERTEQ_64` checks.
- No assembler pattern scanning is performed.
