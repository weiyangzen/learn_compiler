# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_s32.c

## Purpose
This file validates SVE2.1 quadword gather loads for signed 32-bit elements. It ensures that typed `svld1q_gather_*_s32` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` handles vector-of-base-address gathers and `TEST_LOAD_GATHER_SZ` handles scalar-base plus vector offset/index gathers.
- Main interfaces are `svint32_t`, `int32_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_s32`, `svld1q_gather_u64base_offset_s32`, `svld1q_gather_u64base_index_s32`, `svld1q_gather_s64offset_s32`, `svld1q_gather_u64offset_s32`, `svld1q_gather_s64index_s32`, and `svld1q_gather_u64index_s32`.
- Tied and untied base-vector cases are separated by using `z0` or `z1`.

## Control Flow
- The file assembles only for `aarch64_asm_sve2p1_ok` and otherwise compile-checks.
- `+sve2p1` is enabled and `STREAMING_COMPATIBLE` mode is skipped.
- Coverage includes tied/untied base-vector gathers, scalar offsets (`x0`, `-4,0,7`), scalar index forms (`x0`, `-1,0,5` scaled to `-4,0,20`), scalar-base plus signed/unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. Tied vector-index cases are `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's signed-32 gather lowering and DejaGNU assembly matching.

## Integration Points
- Confirms lowering from typed and generic gather APIs to backend `ld1q`.
- Exercises 32-bit scaling through `lsl #2` and vector-side `lsl` preprocessing, plus tied/untied register handling for the address vector.

## Risks
- Expected-failure tied vector-index cases document a known limitation rather than a strict passing path.
- Problems can originate in gather overload selection, size scaling, tied-register constraints, or backend pattern matching.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` and an ILP32 exclusion.
- Passing means all non-`xfail` scenarios matched acceptable `ld1q` gather assembly.
