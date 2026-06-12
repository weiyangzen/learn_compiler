# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_bf16.c

## Purpose
This file tests SVE2.1 quadword gather loads for bfloat16 elements. It verifies that the typed `svld1q_gather_*_bf16` intrinsics and their generic gather aliases lower to `ld1q {zN.q}, p0/z, [...]` with the expected base-vector and offset/index forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers gathers driven by a vector of 64-bit base addresses, while `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector-offset or vector-index forms.
- The main types and intrinsics are `svbfloat16_t`, `bfloat16_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_bf16`, `svld1q_gather_u64base_offset_bf16`, `svld1q_gather_u64base_index_bf16`, `svld1q_gather_s64offset_bf16`, `svld1q_gather_u64offset_bf16`, `svld1q_gather_s64index_bf16`, and `svld1q_gather_u64index_bf16`.
- The destination vector is typically `z0`, and the file distinguishes tied and untied use of the base-address vector (`z0` versus `z1`).

## Control Flow
- The file assembles only for `aarch64_asm_sve2p1_ok` targets and otherwise compile-checks only.
- It enables `+sve2p1` and explicitly skips `STREAMING_COMPATIBLE` mode.
- Coverage spans tied/untied base-vector gathers, scalar offsets with representative constants (`-2,0,6` for byte offsets at bfloat16 width), scalar index forms with scaled constants (`x0`, `-1,0,5`), scalar-base plus signed or unsigned 64-bit vector offsets, and signed/unsigned 64-bit vector index forms. The tied vector-index cases are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's SVE2.1 gather-load lowering and DejaGNU `check-function-bodies`.

## Integration Points
- Validates lowering of multiple ACLE overload families to backend `ld1q` gather instructions.
- Confirms element-size scaling: bf16 offsets are raw byte constants like `-2` and `6`, while index forms materialize scaled byte displacements such as `5 -> 10`.
- Exercises tied-register behavior, untied-register behavior, and vector-index preprocessing via `add` for 16-bit element scaling.

## Risks
- The tied signed/unsigned vector-index forms are expected failures, which documents a known backend limitation and weakens strict pass/fail semantics for those paths.
- Regressions can hide in gather overload routing, element-size scaling, tied-register hazards, or assembler pattern selection if another accepted sequence still matches.

## Test/Build Signals
- Final validation is `check-function-bodies "**" "" "-DCHECK_ASM"` with `{ target { ! ilp32 } }`.
- Passing means all non-`xfail` gather scenarios matched their expected `ld1q` assembly shapes.
