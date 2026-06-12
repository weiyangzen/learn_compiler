# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvabsd-2.c

## Purpose
This runtime correctness test is the unsigned counterpart to `lasx-xvabsd-1.c`. It validates unsigned absolute-difference intrinsics for all major integer lane widths.

## Important APIs/Data Structures
- Includes `../simd_correctness_check.h` and `<lasxintrin.h>`.
- Uses `__m256i` vectors for all active checks.
- Intrinsics exercised: `__lasx_xvabsd_bu`, `__lasx_xvabsd_hu`, `__lasx_xvabsd_wu`, `__lasx_xvabsd_du`.
- `ASSERTEQ_64` is the result comparator.

## Control Flow
`main()` consists of a long sequence of explicit cases:
1. Initialize operand and expected vectors through 64-bit chunk stores.
2. Call one unsigned `xvabsd` intrinsic.
3. Assert equality with the expected result.
4. Continue through edge cases like zero inputs, all-ones patterns, mixed sign-bit-looking payloads, and large-lane unsigned differences.
There are 42 assertion points overall.

## Dependencies
- LASX intrinsic/runtime support.
- `simd_correctness_check.h`.
- `-mlasx -w -fno-strict-aliasing`.

## Integration Points
- Validates unsigned semantic variants that compile-only builtin coverage cannot distinguish at runtime.
- Shares the same testing idiom as the signed file, making the pair useful for catching signed/unsigned lowering confusion.

## Risks
- Like the signed file, it relies on aliasing-tolerant compilation.
- The many literal constants make the file effective but harder to audit manually.

## Test/Build Signals
- Runtime correctness is governed by `ASSERTEQ_64`.
- Case distribution from the source: 7 byte-unsigned checks, 12 halfword-unsigned checks, 15 word-unsigned checks, and 8 doubleword-unsigned checks.
