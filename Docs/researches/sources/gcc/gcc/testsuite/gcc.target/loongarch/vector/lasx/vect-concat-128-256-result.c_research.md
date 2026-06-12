# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-concat-128-256-result.c

## Purpose
This runtime test validates LASX helpers that build a 256-bit vector from two 128-bit inputs and helpers that cast a 128-bit value into a 256-bit carrier. It checks integer, single-precision, and double-precision variants with exact expected lane ordering.

## Important APIs/Data Structures
- Uses both 128-bit and 256-bit vector types: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`.
- Calls `__lasx_concat_128_s`, `__lasx_concat_128_d`, `__lasx_concat_128`, plus cast helpers `__lasx_cast_128_s/d` and `__lasx_cast_128`.
- Uses `ASSERTEQ_32` and `ASSERTEQ_64` from `../simd_correctness_check.h`.

## Control Flow
- `main` seeds 128-bit source vectors with explicit lane constants.
- It constructs expected 256-bit results in low/high half order, calls the concat helper, and checks the output.
- It also verifies that the cast helpers preserve the lower 128-bit payload in the expected way.

## Dependencies
- `<lasxintrin.h>`.
- `../simd_correctness_check.h`.
- `dg-options "-mabi=lp64d -O2 -mlasx -w -fno-strict-aliasing"`.

## Integration Points
- Execute test complementing the assembly-oriented `vect-concat-128-256.c`.
- Verifies semantic lane placement across type families, not just emitted instructions.

## Risks
- Exact constants are hand-maintained and easy to transpose.
- The cast checks rely on macro behavior in the assertion harness to compare 128-bit and 256-bit carriers sensibly.

## Test/Build Signals
- Runtime success via assertion macros and exit status `0`.
- No assembly scans in this file.
