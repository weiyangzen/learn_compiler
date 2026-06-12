# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_f64.c

## Purpose
This file tests GCC’s lowering of 64-bit floating-point SVE multiply intrinsics under the default floating-point mode. It checks that typed and overloaded ACLE calls map to the intended `fmul` instruction shapes.

## Important APIs/Data Structures
Key APIs are `svmul_f64_m`, `svmul_f64_z`, `svmul_f64_x`, `svmul_n_f64_m`, `svmul_n_f64_z`, `svmul_n_f64_x`, together with overloaded `svmul_m`, `svmul_z`, and `svmul_x`. The harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. Important data structures are `svfloat64_t`, scalar `double`, predicate `p0`, and vector operands in `z0` through `z2`.

## Control Flow
The file exercises merge, zeroing, and `_x` predicate modes with tied and untied destination patterns. It covers vector-vector multiplies, scalar-register multiplies from `d4`, immediate constants `1`, `0.5`, and `2`, and fully-active `svptrue_b64` cases. Each macro body is paired with a regex comment that constrains the exact `movprfx`, `fmov`, and `fmul` sequence GCC should emit.

## Dependencies
`test_sve_acle.h` supplies the macro framework and intrinsic declarations. The DejaGnu footer `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }` drives the actual validation pass over generated assembly.

## Integration Points
The file integrates ACLE typed intrinsics, overloaded aliases, predicate semantics, and the AArch64 SVE backend. It is effectively a contract that frontend spelling and operand relationships survive instruction selection unchanged enough to match the documented assembly regexes.

## Risks
Default floating-point semantics can constrain some canonicalizations more than the non-trapping variants, so regressions may appear as changed `movprfx` placement or constant materialization rather than outright wrong arithmetic. The tied/untied cases are also sensitive to register allocation changes that preserve meaning but violate the expected instruction form.

## Test/Build Signals
The build signal is the final `check-function-bodies` match across 42 generated functions. Expected instructions include `fmul`, `fmov`, `mov`, `movprfx`, and `ptrue`.
