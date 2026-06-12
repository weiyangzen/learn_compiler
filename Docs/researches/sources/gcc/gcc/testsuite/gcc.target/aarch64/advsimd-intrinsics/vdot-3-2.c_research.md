# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vdot-3-2.c

## Purpose
This assemble-time test is the big-endian companion to the mixed signed/unsigned dot-product body checks. It ensures the same intrinsic family still maps to the intended instructions under `-mbig-endian`.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vusdot_s32`, `vusdotq_s32`, `vusdot_lane_s32`, `vusdot_laneq_s32`, `vusdotq_lane_s32`, `vusdotq_laneq_s32`, `vsudot_lane_s32`, `vsudot_laneq_s32`.

## Control Flow
- The functions mirror the mixed signed/unsigned dot-product wrappers from the little-endian body-check file.
- Control flow remains trivial; the meaningful difference is the big-endian compilation mode requested by the test directives.

## Dependencies
- Direct includes: `arm_neon.h`.
- DejaGNU gating and options are embedded inline, for example `{ dg-do assemble { target { aarch64*-*-* } } }`, `{ dg-require-effective-target stdint_types_mbig_endian }`, `{ dg-require-effective-target arm_v8_2a_i8mm_ok }`, `{ dg-add-options arm_v8_2a_i8mm }`, `{ dg-additional-options "-mbig-endian -save-temps" }`, `{ dg-final { check-function-bodies "**" "" {-O[^0]} } }`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Assembler or function-body checks tie this file directly to GCC instruction selection and printed assembly stability.

## Risks
- The checks are sensitive to optimizer and printer changes because they assert specific opcode spellings, counts, or function-body shapes in assembly output.
- Coverage is target-dependent; unsupported FP16, BF16, dot-product, complex, or endianness configurations will skip the test entirely rather than exercising the code path.

## Test/Build Signals
- Build signal: the file is assembled and then post-processed by body or assembler regex checks.
- Post-build signal: `check-function-bodies` validates the exact instruction sequence shape inside annotated functions.
