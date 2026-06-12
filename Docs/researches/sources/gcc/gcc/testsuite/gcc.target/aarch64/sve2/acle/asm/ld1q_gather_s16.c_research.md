# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_s16.c

## Purpose
This file checks SVE2.1 quadword gather loads for signed 16-bit elements. It verifies that typed `svld1q_gather_*_s16` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-of-address-base forms, and `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index forms.
- Key interfaces are `svint16_t`, `int16_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_s16`, `svld1q_gather_u64base_offset_s16`, `svld1q_gather_u64base_index_s16`, `svld1q_gather_s64offset_s16`, `svld1q_gather_u64offset_s16`, `svld1q_gather_s64index_s16`, and `svld1q_gather_u64index_s16`.
- The file distinguishes tied and untied address-vector usage through `z0` and `z1`.

## Control Flow
- Assemble-only testing is used when `aarch64_asm_sve2p1_ok` is available; other targets compile-check the file.
- `+sve2p1` is enabled, and `STREAMING_COMPATIBLE` is explicitly skipped.
- The matrix includes tied/untied base-vector gathers, scalar offsets (`x0`, `-2,0,6`), scalar index forms (`x0`, `-1,0,5` scaled to `-2,0,10`), scalar-base plus signed/unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. Tied vector-index cases are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's signed-halfword gather lowering and DejaGNU body matching.

## Integration Points
- Validates lowering from typed and generic signed-16 gather APIs to backend `ld1q`.
- Exercises 16-bit scaling through `lsl #1` or vector-side `add` preprocessing, along with tied/untied address-vector handling.

## Risks
- The tied vector-index cases are known expected failures, which weakens those paths as hard regression indicators.
- Regressions can come from signed gather overload routing, element-size scaling, tied-register hazards, or backend gather pattern selection.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` under `{ target { ! ilp32 } }`.
- Passing means all non-`xfail` gather scenarios matched acceptable `ld1q` assembly.
