# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsubwod-1.c

## Purpose
This file is the signed odd-lane counterpart to the even-lane widening-subtract tests. It validates that LASX `xvsubwod` intrinsics widen the odd source lanes with signed semantics before subtraction.

## Important APIs/Data Structures
- `__m256i` carries all meaningful operands and expected results.
- `ASSERTEQ_64` provides 256-bit equality checks.
- The exercised API surface is the signed odd-lane family: `__lasx_xvsubwod_h_b`, `__lasx_xvsubwod_w_h`, `__lasx_xvsubwod_d_w`, and `__lasx_xvsubwod_q_d`.

## Control Flow
- `main` repeatedly seeds operand vectors via scalar stores into each 64-bit chunk.
- After each seed, it invokes one widening-subtract intrinsic on odd lanes and checks the full vector result.
- The sequence spans multiple width transitions and edge-oriented constants before returning `0`.

## Dependencies
- `<lasxintrin.h>` for LASX intrinsic declarations.
- `../simd_correctness_check.h` for assertion helpers.
- `-mlasx -w -fno-strict-aliasing` from the DejaGnu options line.

## Integration Points
- Execute test within `gcc.target/loongarch/vector/lasx`.
- Provides signed odd-lane coverage that complements the `xvsubwev` tests.
- Helps catch backend mistakes in lane selection, sign extension, or result packing.

## Risks
- The test is manual and large, so it is easy to introduce wrong expected constants during maintenance.
- It depends on the local vector layout and scalar-punning initialization strategy.
- Template-generated unused locals make the body noisier and can obscure the active verification logic.

## Test/Build Signals
- Built with LASX enabled and warnings suppressed.
- Runtime success is determined by the assertion harness and process exit status.
- No explicit assembly matching is used here.
