# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mls_lane_f64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for floating-point lane multiply-subtract on 64-bit floating-point elements. It verifies that the typed intrinsic `svmls_lane_f64` and overloaded alias `svmls_lane` lower to the exact `fmls` forms described by the inline regex bodies.

## Important APIs/Data Structures
Primary entry points are `svmls_lane_f64` and `svmls_lane`, wrapped by `TEST_DUAL_LANE_REG`, `TEST_DUAL_Z`, `TEST_UNIFORM_Z`. The central data structure is `svfloat64_t` in SVE `z` registers, with the lane selector encoded as an immediate and helper function generation supplied by `test_sve_acle.h`.

## Control Flow
The file is a fixed matrix of wrapper functions rather than dynamic control flow: aliasing cases (`tied1`, `tied2`, `tied3`, `untied`), explicit lane indices from `0` through `1`, and special register cases covering `z7` as the highest straightforward low-register lane source; `z15` as a boundary case for direct lane use; `z16` as a high-numbered source that must be remapped into an encodable lane register. The real control question is whether GCC can emit `fmls` directly or must add `movprfx`, a temporary move, or save/restore scaffolding before the fused operation.

## Dependencies
The only explicit include is `test_sve_acle.h`, which provides the `TEST_*` harness macros and ACLE declarations. Test orchestration is driven by DejaGnu directives `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` and the testsuite `check-function-bodies` helper that matches each generated wrapper against the preceding regex block.

## Integration Points
Each wrapper ties together ACLE frontend calls, overloaded intrinsic resolution, and GCC backend instruction selection for lane encodings. The explicit high-register source cases make these files targeted integration checks for register allocation and lane rematerialization logic.

## Risks
The main risks are incorrect lane-immediate handling, unnecessary or missing `movprfx`, and failure to remap awkward lane-source registers into legal encodings. Because the checks are regex-based assembly contracts, even semantically-correct codegen can fail if the copy/save sequence around `fmls` changes unexpectedly.

## Test/Build Signals
The primary signal is `check-function-bodies` over 8 generated wrappers. The expected assembly is centered on `fmls` with supporting moves or spills only in the special-register cases, and the lane coverage extends through index `1` for this element width.

