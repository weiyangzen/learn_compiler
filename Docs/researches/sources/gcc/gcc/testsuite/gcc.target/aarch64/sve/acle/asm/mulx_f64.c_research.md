# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulx_f64.c

## Purpose
This file tests 64-bit floating-point exact multiply for SVE ACLE. It verifies that the backend emits `fmulx` with the correct predication and operand-setup behavior.

## Important APIs/Data Structures
Key APIs are `svmulx_f64_m`, `svmulx_f64_z`, `svmulx_f64_x`, `svmulx_n_f64_m`, `svmulx_n_f64_z`, `svmulx_n_f64_x`, and overloaded `svmulx_m`, `svmulx_z`, `svmulx_x`. The harness uses `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. The important data types are `svfloat64_t`, scalar `double`, and `svptrue_b64`.

## Control Flow
The file covers vector-vector cases, scalar-register cases via `d4`, and immediate constants `1`, `0.5`, and `2` across `_m`, `_z`, and `_x` modes. Tied and untied variants check when the backend can reuse a destination directly versus when it must seed it with `movprfx`.

## Dependencies
It depends on `test_sve_acle.h` for declarations and harness macros, and on the common DejaGnu `check-function-bodies` verification step.

## Integration Points
This test joins ACLE exact-multiply intrinsics with the SVE `fmulx` instruction selector. It ensures that different spelling forms and predicate modes all converge on the intended 64-bit backend pattern.

## Risks
Backend maintenance could accidentally fold `fmulx` cases into ordinary multiply handling or change constant materialization around `fmov`. The file also treats register-tie behavior as contractual, so allocator changes can be noisy.

## Test/Build Signals
The primary signal is `check-function-bodies` passing across 42 generated functions. Expected instructions include `fmulx`, `fmov`, `mov`, `movprfx`, and `ptrue`.
