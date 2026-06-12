# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vseq.c

## Purpose
This file is a runtime correctness test for signed LSX vector equality intrinsics. It verifies that `__lsx_vseq_b`, `__lsx_vseq_h`, `__lsx_vseq_w`, and `__lsx_vseq_d` produce per-lane all-ones masks when operands are equal and zero masks when they are not.

## Important APIs/data structures
- `__m128i`, `__m128`, `__m128d`: LSX vector container types used for integer, float, and double declarations, although only `__m128i` participates in the checks.
- `__lsx_vseq_b`, `__lsx_vseq_h`, `__lsx_vseq_w`, `__lsx_vseq_d`: equality intrinsics under test for 8-, 16-, 32-, and 64-bit lanes.
- `ASSERTEQ_64(__LINE__, expected, actual)`: testsuite helper from `../simd_correctness_check.h` that compares 128-bit outputs as paired 64-bit chunks.
- The test populates vectors by storing into `((unsigned long *)&vec[index])`, which is the local pattern used to define exact bit layouts.

## Control flow
`main` is a straight-line sequence of around 50 test cases. Each case:
1. Initializes `__m128i_op0`, `__m128i_op1`, and `__m128i_result`.
2. Calls one of the `vseq` intrinsics.
3. Verifies the returned mask with `ASSERTEQ_64`.
4. Proceeds to the next case with no branching except the final `return 0`.

The cases intentionally mix full equality, full inequality, partial lane matches, zero vectors, negative-looking bit patterns, and boundary-style constants to exercise lane-wise behavior rather than scalar equality.

## Dependencies
- `../simd_correctness_check.h` for assertion macros and the runtime checking contract.
- `<lsxintrin.h>` for LSX intrinsic declarations and vector types.
- GCC testsuite driver behavior from the leading `dg-options` directive: `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Lives under the GCC LoongArch LSX testsuite and is expected to run as part of the target-specific regression suite.
- Depends on compiler support for lowering the intrinsic calls to LSX instructions and for preserving the exact lane semantics encoded in the expected masks.
- Uses the shared SIMD correctness harness pattern seen across neighboring LSX tests, so failures should integrate with standard GCC testsuite reporting.

## Risks
- The test uses pointer punning into vector objects; `-fno-strict-aliasing` is explicitly required to keep that setup stable.
- It validates concrete data points, not an exhaustive equality specification, so regressions outside the chosen lane patterns may still escape.
- Unused local scalar/vector variables are present because the file follows a generator-style template; they do not affect behavior but can obscure the minimal logic.

## Test/build signals
- `dg-options` requires `-mlsx`, suppresses warnings with `-w`, and disables strict aliasing assumptions.
- The file is a runtime test with `main`, not an assembler scan.
- There are 50 `ASSERTEQ_64` checks.
- Successful execution means every intrinsic call matched the expected 128-bit mask and `main` returned `0`.
