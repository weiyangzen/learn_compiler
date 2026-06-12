# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-extract-256-128-result.c

## Purpose
This runtime test validates extraction of the low and high 128-bit halves from 256-bit LASX vectors. It covers integer, float, and double forms with bit-exact expected outputs.

## Important APIs/Data Structures
- Uses `__lasx_extract_128_lo_s/hi_s`, `__lasx_extract_128_lo_d/hi_d`, and `__lasx_extract_128_lo/hi`.
- Mixes `__m256*` inputs with `__m128*` expected outputs.
- Assertion helpers `ASSERTEQ_32` and `ASSERTEQ_64` verify correctness.

## Control Flow
- `main` seeds one 256-bit vector per type family with ordered constants.
- It derives expected low and high 128-bit halves, invokes extraction helpers, and checks each result.
- The test returns `0` after all low/high cases succeed.

## Dependencies
- `<lasxintrin.h>`.
- `../simd_correctness_check.h`.
- LASX compile options with strict-aliasing disabled for setup code.

## Integration Points
- Runtime semantic companion to the assembly test `vect-extract-256-128.c`.
- Guards lane ordering and half-selection semantics for builtins shared by other vector transformations.

## Risks
- Handwritten constants make the test concise but susceptible to lane-order mistakes.
- The file validates only one representative layout per type family.

## Test/Build Signals
- Execute test with assertion-based pass/fail.
- No assembly scanning inside this file.
