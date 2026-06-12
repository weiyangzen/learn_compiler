# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_8.c

## Purpose
This file is a tiny intrinsic/codegen regression for explicit ZT0 operations in a shared-state function. It ensures GCC lowers `svzero_zt(0)` and `svwrite_lane_zt_f32` inside an `__arm_streaming __arm_inout("zt0")` function and still emits the `zero` instruction sequence expected by the backend tests.

## Important APIs/Data Structures
- Key intrinsics are `svfloat32_t, svzero_zt, svwrite_lane_zt_f32` from `<arm_sme.h>`.
- The only body is `foo`, which accepts an `svfloat32_t` vector and writes one lane into tile register 0.
- The function is constrained by `__arm_inout("zt0")` plus `#pragma GCC target "+sme2+sme-lutv2"`.

## Control Flow
`foo` is straight-line: it zeroes ZT0, writes a single f32 lane into tile 0, and returns. The only harness assertion is a `scan-assembler "zero"` directive, so the test is intentionally targeted at one lowering property.

## Dependencies
- Depends on `<arm_sme.h>` and the `+sme-lutv2` target extension for the lane-write intrinsic path.
- Uses `-O3 -fomit-frame-pointer -fno-optimize-sibling-calls` to stabilize code shape.

## Integration Points
This integrates ACLE ZT0 intrinsics with the SME2 backend and the LUTv2 extension path. It is a compact sanity check that explicit tile writes still reach the intended instruction selection.

## Risks
Coverage is extremely narrow: only one function and one positive assembly scan. It does not validate the later lane-write instruction text directly, only the presence of the preceding zeroing sequence.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2+sme-lutv2"`.
- Includes: `arm_sme.h`.
- Asm scan directives: 1 `scan-assembler`.
- Build-shaping options are embedded in the source via `// { dg-options "-O3 -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
