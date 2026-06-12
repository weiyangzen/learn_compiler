# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_f64.c

## Purpose
This file validates SVE2.1 quadword gather loads for double-precision elements. It checks that typed `svld1q_gather_*_f64` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` is used for vector-of-base-address gathers and `TEST_LOAD_GATHER_SZ` for scalar-base plus vector offset/index gathers.
- The relevant interfaces are `svfloat64_t`, `float64_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_f64`, `svld1q_gather_u64base_offset_f64`, `svld1q_gather_u64base_index_f64`, `svld1q_gather_s64offset_f64`, `svld1q_gather_u64offset_f64`, `svld1q_gather_s64index_f64`, and `svld1q_gather_u64index_f64`.
- Tied and untied address-vector cases are separated by using `z0` or `z1` as the base-address vector.

## Control Flow
- The file assembles on `aarch64_asm_sve2p1_ok` targets and otherwise compile-checks only.
- It enables `+sve2p1` and explicitly skips `STREAMING_COMPATIBLE`.
- Coverage spans tied/untied base-vector gathers, scalar offsets (`x0`, `-8,0,5`), scalar index forms (`x0`, `-1,0,5` with scaling to `-8,0,40`), scalar-base plus signed and unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. Tied vector-index cases are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's f64 gather lowering and the DejaGNU body-checking helpers.

## Integration Points
- Confirms lowering from typed and generic gather APIs to backend `ld1q` instructions.
- Exercises element-size scaling through `lsl #3` for scalar indices and vector-side `lsl` preprocessing for 64-bit vector index forms.
- Also checks tied versus untied register constraints on the address-vector operand.

## Risks
- The explicit `xfail` markers show known tied vector-index limitations, so those paths do not behave as hard regressions.
- Failures elsewhere can indicate incorrect scaling, broken gather overload selection, tied-register hazards, or backend pattern mismatches.

## Test/Build Signals
- Final validation uses `check-function-bodies` with `-DCHECK_ASM` and an ILP32 exclusion.
- Passing means all non-`xfail` gather scenarios emitted acceptable `ld1q` assembly.
