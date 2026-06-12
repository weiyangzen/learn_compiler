# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/nmad_f64.c

## Purpose
This file tests 64-bit floating-point negative fused multiply-add for SVE. It checks that `svnmad` intrinsics map to the correct fused backend instruction forms.

## Important APIs/Data Structures
Key APIs are `svnmad_f64_m`, `svnmad_f64_z`, `svnmad_f64_x`, `svnmad_n_f64_m`, `svnmad_n_f64_z`, `svnmad_n_f64_x`, and overloaded `svnmad_m`, `svnmad_z`, `svnmad_x`. The harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. Important types are `svfloat64_t`, scalar `double`, and `svptrue_b64`.

## Control Flow
The file covers vector-vector, scalar-register via `d4`, and immediate `2` fused operations across `_m`, `_z`, and `_x` modes. Tied1/tied2/tied3 variants exercise different aliasing scenarios, and some regexes allow `fnmla` as an equivalent lowering when the accumulator tie makes that form more natural.

## Dependencies
The file depends on `test_sve_acle.h` and the normal DejaGnu `check-function-bodies` matcher. No special compile flags are present.

## Integration Points
This test sits at the boundary between ACLE fused negative multiply-add intrinsics and the AArch64 SVE floating-point fused instruction selector. It confirms that typed and overloaded forms remain synchronized under all tested operand arrangements.

## Risks
Fused negative operations are especially prone to canonicalization differences, so the exact instruction form may shift between `fnmad` and `fnmla` while preserving meaning. Register-tie and `movprfx` behavior are additional maintenance-sensitive areas.

## Test/Build Signals
The pass signal is successful `check-function-bodies` matching across 35 functions. Expected assembly includes `fnmad`, `fnmla`, `movprfx`, `fmov`, and `ptrue`.
