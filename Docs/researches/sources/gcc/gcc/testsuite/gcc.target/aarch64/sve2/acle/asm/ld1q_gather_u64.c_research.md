# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_u64.c

## Purpose
This file tests SVE2.1 quadword gather loads for unsigned 64-bit elements. It verifies that typed `svld1q_gather_*_u64` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-of-base-address gathers and `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index gathers.
- Key interfaces are `svuint64_t`, `uint64_t`, `svint64_t`, `svld1q_gather_u64base_u64`, `svld1q_gather_u64base_offset_u64`, `svld1q_gather_u64base_index_u64`, `svld1q_gather_s64offset_u64`, `svld1q_gather_u64offset_u64`, `svld1q_gather_s64index_u64`, and `svld1q_gather_u64index_u64`.
- Tied and untied address-vector usage is split between `z0` and `z1`.

## Control Flow
- The file assembles only when `aarch64_asm_sve2p1_ok` is present and otherwise compile-checks only.
- `+sve2p1` is enabled and `STREAMING_COMPATIBLE` mode is skipped.
- The scenario set covers tied/untied base-vector gathers, scalar offsets (`x0`, `-8,0,5`), scalar index forms (`x0`, `-1,0,5` scaled to `-8,0,40`), scalar-base plus signed/unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. The tied vector-index cases are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's unsigned-64 gather lowering and DejaGNU body checking.

## Integration Points
- Confirms lowering from typed and generic unsigned-64 gather APIs to backend `ld1q`.
- Exercises 64-bit size scaling via `lsl #3` and vector-side `lsl` preprocessing, along with tied/untied address-vector constraints.

## Risks
- Tied vector-index expected failures reflect known limitations rather than strict passing paths.
- Regressions can appear in overload routing, size scaling, tied-register handling, or backend gather-pattern selection.

## Test/Build Signals
- The final signal is `check-function-bodies` with `-DCHECK_ASM` under `{ target { ! ilp32 } }`.
- Passing means all non-`xfail` gather scenarios matched acceptable `ld1q` assembly.
