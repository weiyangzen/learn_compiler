# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1q_gather_f16.c

## Purpose
This file validates SVE2.1 quadword gather loads for half-precision floating-point elements. It checks that typed `svld1q_gather_*_f16` intrinsics and generic gather aliases lower to the expected `ld1q` forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-of-address-base forms, and `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index forms.
- Core interfaces are `svfloat16_t`, `float16_t`, `svuint64_t`, `svint64_t`, `svld1q_gather_u64base_f16`, `svld1q_gather_u64base_offset_f16`, `svld1q_gather_u64base_index_f16`, `svld1q_gather_s64offset_f16`, `svld1q_gather_u64offset_f16`, `svld1q_gather_s64index_f16`, and `svld1q_gather_u64index_f16`.
- The file distinguishes tied versus untied address-vector use (`z0` versus `z1`).

## Control Flow
- The source assembles for `aarch64_asm_sve2p1_ok` and otherwise compile-checks only.
- `+sve2p1` is enabled and `STREAMING_COMPATIBLE` builds are explicitly skipped.
- Scenario coverage includes tied/untied base-vector gathers, scalar offsets (`x0`, `-2,0,6`), scalar index forms (`x0`, `-1,0,5` with size scaling), scalar-base plus signed or unsigned 64-bit vector offsets, and signed or unsigned 64-bit vector index forms. Tied vector-index forms are marked `xfail`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's f16 gather-load lowering and DejaGNU `check-function-bodies`.

## Integration Points
- Confirms lowering from typed and generic ACLE gather APIs to backend `ld1q` gather instructions.
- Exercises 16-bit element scaling, where scalar indices become byte displacements using `lsl #1` or vector preprocessing via `add`.
- Tests tied-register behavior, untied-register behavior, and the handling of signed versus unsigned vector-index inputs.

## Risks
- The explicit `xfail` entries document known tied vector-index shortcomings, so they are not strict regression alarms.
- Failures can stem from gather overload routing, size-scaling mistakes, tied-register hazards, or backend gather pattern selection.

## Test/Build Signals
- Final validation uses `check-function-bodies` with `-DCHECK_ASM` and excludes ILP32.
- Passing means all non-`xfail` gather scenarios emitted acceptable `ld1q` assembly.
