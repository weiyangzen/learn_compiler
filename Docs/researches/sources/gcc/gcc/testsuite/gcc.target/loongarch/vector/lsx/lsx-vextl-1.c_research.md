# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vextl-1.c

## Purpose
This runtime test validates `__lsx_vextl_q_d`, the signed low-half extension from a 64-bit lane into a 128-bit result shape. The expected outputs show the low doubleword preserved in the low half and sign information propagated into the upper half.

## Important APIs/Data Structures
- `__lsx_vextl_q_d` is the only intrinsic under test.
- `__m128i` stores both the source vector and the extended result.
- `ASSERTEQ_64` is the comparison mechanism.

## Control Flow
- `main` is a sequence of compact cases.
- Each case sets a 128-bit source, applies `__lsx_vextl_q_d`, and checks whether the result reflects signed extension of the low 64-bit lane.
- Cases include zero, negative low-lane values, positive values, and uniform patterns.

## Dependencies
- Requires `lsxintrin.h` and the shared SIMD assertion header.
- Uses testsuite options `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Protects signed extension semantics for a specialized LSX widening/extract primitive.
- Complements the unsigned `vextl` file to separate sign-handling regressions from lane-selection regressions.

## Risks
- The instruction semantics are less obvious than common arithmetic ops, so future maintainers may need to infer behavior from expected vectors.
- Limited case count means the file is clear but narrow.

## Test/Build Signals
- Requires LSX support at compile time.
- Runtime signal is success of all `ASSERTEQ_64` assertions.
- No assembler scans are present.
