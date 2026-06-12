# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_f32.c

## Purpose
This file tests SVE2.1 quadword gather loads for single-precision floating-point elements. It verifies that typed `svld1q_gather_*_f32` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` handles vector-of-base-address forms; `TEST_LOAD_GATHER_SZ` handles scalar-base plus vector offset/index forms.
- Main interfaces are `svfloat32_t`, `float32_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_f32`, `svld1q_gather_u64base_offset_f32`, `svld1q_gather_u64base_index_f32`, `svld1q_gather_s64offset_f32`, `svld1q_gather_u64offset_f32`, `svld1q_gather_s64index_f32`, and `svld1q_gather_u64index_f32`.
- The file contrasts tied and untied address-vector usage by loading from `z0` and `z1`.

## Control Flow
- The source assembles only when `aarch64_asm_sve2p1_ok` is present; otherwise it is compile-tested.
- `+sve2p1` is forced and `STREAMING_COMPATIBLE` mode is skipped.
- Coverage includes tied/untied base-vector gathers, scalar offsets (`x0`, `-4,0,7`), scalar index forms (`x0`, `-1,0,5` with scaling to `-4,0,20`), scalar-base plus signed and unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. Tied vector-index cases are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's 32-bit gather lowering and DejaGNU assembly matching.

## Integration Points
- Validates lowering from typed and generic ACLE gather entry points to backend `ld1q` patterns.
- Exercises element-size scaling through `lsl #2` for scalar indices and vector-side `lsl` preprocessing for 64-bit vector index forms.
- Also checks tied-register constraints and untied-register alternatives.

## Risks
- Tied vector-index cases are expected failures, documenting known limitations rather than strict passing paths.
- Regressions can arise in size scaling, gather overload selection, tied-register handling, or backend pattern matching.

## Test/Build Signals
- The final signal is `check-function-bodies "**" "" "-DCHECK_ASM"` under `{ target { ! ilp32 } }`.
- Passing means all non-`xfail` gather scenarios matched acceptable `ld1q` forms.
