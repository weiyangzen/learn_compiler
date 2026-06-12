# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_s64.c

## Purpose
This file checks SVE2.1 quadword gather loads for signed 64-bit elements. It verifies that typed `svld1q_gather_*_s64` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-of-base-address forms; `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index forms.
- Relevant interfaces are `svint64_t`, `int64_t`, `svuint64_t`, `svld1q_gather_u64base_s64`, `svld1q_gather_u64base_offset_s64`, `svld1q_gather_u64base_index_s64`, `svld1q_gather_s64offset_s64`, `svld1q_gather_u64offset_s64`, `svld1q_gather_s64index_s64`, and `svld1q_gather_u64index_s64`.
- Tied and untied address-vector scenarios use `z0` and `z1`.

## Control Flow
- The file assembles on `aarch64_asm_sve2p1_ok` and otherwise compile-checks only.
- It enables `+sve2p1` and skips `STREAMING_COMPATIBLE`.
- The scenario set spans tied/untied base-vector gathers, scalar offsets (`x0`, `-8,0,5`), scalar index forms (`x0`, `-1,0,5` scaled to `-8,0,40`), scalar-base plus signed/unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. The tied vector-index cases are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's signed-64 gather lowering and DejaGNU body-checking helpers.

## Integration Points
- Validates lowering from typed and generic gather interfaces to backend `ld1q`.
- Exercises 64-bit element scaling through `lsl #3` for scalar indices and vector-side `lsl` preprocessing for vector index forms, plus tied/untied address-vector behavior.

## Risks
- Tied vector-index cases are expected failures, reducing their value as hard regressions.
- Failures elsewhere can indicate scaling bugs, overload-resolution issues, tied-register hazards, or backend gather-pattern regressions.

## Test/Build Signals
- Final validation uses `check-function-bodies` with `-DCHECK_ASM` and excludes ILP32.
- Passing means all non-`xfail` gather scenarios emitted acceptable `ld1q` assembly.
