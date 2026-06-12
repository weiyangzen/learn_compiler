# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_u32.c

## Purpose
This file validates SVE2.1 quadword gather loads for unsigned 32-bit elements. It checks that typed `svld1q_gather_*_u32` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` is used for vector-of-base-address gathers and `TEST_LOAD_GATHER_SZ` for scalar-base plus vector offset/index gathers.
- Main interfaces are `svuint32_t`, `uint32_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_u32`, `svld1q_gather_u64base_offset_u32`, `svld1q_gather_u64base_index_u32`, `svld1q_gather_s64offset_u32`, `svld1q_gather_u64offset_u32`, `svld1q_gather_s64index_u32`, and `svld1q_gather_u64index_u32`.
- Tied and untied address-vector cases use `z0` and `z1`.

## Control Flow
- The file assembles only on `aarch64_asm_sve2p1_ok` targets and otherwise compile-checks only.
- It enables `+sve2p1` and skips `STREAMING_COMPATIBLE`.
- The scenario matrix includes tied/untied base-vector gathers, scalar offsets (`x0`, `-4,0,7`), scalar index forms (`x0`, `-1,0,5` scaled to `-4,0,20`), scalar-base plus signed/unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. Tied vector-index paths are `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's unsigned-32 gather lowering and DejaGNU assembly-body checking.

## Integration Points
- Validates lowering from typed and generic unsigned-32 gather APIs to backend `ld1q`.
- Exercises 32-bit size scaling through `lsl #2` and vector-side `lsl` preprocessing, plus tied/untied address-vector constraints.

## Risks
- The tied vector-index forms are expected failures, which documents known backend limitations.
- Other failures can point to scaling bugs, gather overload-routing problems, tied-register hazards, or backend pattern mismatches.

## Test/Build Signals
- Final validation uses `check-function-bodies` with `-DCHECK_ASM` and excludes ILP32.
- Passing means all non-`xfail` gather scenarios emitted acceptable `ld1q` assembly.
