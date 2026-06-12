# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vdot-compile.c

## Purpose
This compile-only file checks that `vdot_u32, vdotq_u32, vdot_lane_u32, vdot_laneq_u32, vdotq_lane_u32, vdotq_laneq_u32` family calls lower to AArch64 `sdot`/`udot` instructions under the requested architecture level. The functions are intentionally tiny wrappers so the assembler patterns stay easy to match.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vdot_u32`, `vdotq_u32`, `vdot_lane_u32`, `vdot_laneq_u32`, `vdotq_lane_u32`, `vdotq_laneq_u32`, `vdot_s32`, `vdotq_s32`.

## Control Flow
- Each function is a single intrinsic wrapper with no extra control flow.
- The real validation happens after compilation, where `dg-final` `scan-assembler-times` directives count the expected `sdot` and `udot` encodings.

## Dependencies
- Direct includes: `arm_neon.h`.
- DejaGNU gating and options are embedded inline, for example `{ dg-do compile { target { aarch64*-*-* } } }`, `{ dg-additional-options "-O3 -march=armv8.2-a+dotprod" }`, `{ dg-final { scan-assembler-times {[us]dot\tv[0-9]+\.2s, v[0-9]+\.8b, v[0-9]+\.8b} 2 } }`, `{ dg-final { scan-assembler-times {[us]dot\tv[0-9]+\.2s, v[0-9]+\.8b, v[0-9]+\.4b\[[0-9]+\]}  4 } }`, `{ dg-final { scan-assembler-times {[us]dot\tv[0-9]+\.4s, v[0-9]+\.16b, v[0-9]+\.16b}  2 } }`, `{ dg-final { scan-assembler-times {[us]dot\tv[0-9]+\.4s, v[0-9]+\.16b, v[0-9]+\.4b\[[0-9]+\]}  4 } }`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Assembler or function-body checks tie this file directly to GCC instruction selection and printed assembly stability.

## Risks
- The checks are sensitive to optimizer and printer changes because they assert specific opcode spellings, counts, or function-body shapes in assembly output.

## Test/Build Signals
- Build signal: the file is compile-only; success is determined by whether compilation emits or avoids the annotated diagnostics.
- Post-build signal: `dg-final` `scan-assembler` directives count specific instruction encodings in the generated assembly.
