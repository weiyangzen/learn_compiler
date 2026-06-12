# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulx_f32.c

## Purpose
This file validates SVE 32-bit floating-point exact multiply lowering. It checks that `svmulx` intrinsics emit `fmulx` rather than ordinary `fmul`.

## Important APIs/Data Structures
Important APIs are `svmulx_f32_m`, `svmulx_f32_z`, `svmulx_f32_x`, `svmulx_n_f32_m`, `svmulx_n_f32_z`, `svmulx_n_f32_x`, and overloaded `svmulx_m`, `svmulx_z`, `svmulx_x`. The file uses `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`, `svfloat32_t`, scalar `float`, and `svptrue_b32`.

## Control Flow
The file exercises vector-vector, scalar-register via `s4`, and immediate `1`, `0.5`, and `2` forms across `_m`, `_z`, and `_x` modes. It encodes tied and untied register layouts in the regexes and adds fully-active predicate coverage through `svptrue_b32`.

## Dependencies
The source depends on `test_sve_acle.h` and the usual `check-function-bodies` directive for final matching.

## Integration Points
This file links ACLE `svmulx` calls with the backend’s `fmulx` selector and register-setup logic. It confirms that typed and overloaded APIs stay aligned across all tested forms.

## Risks
The main risk is opcode confusion between `fmulx` and `fmul`, especially if backend refactoring merges nearby code paths. Immediate materialization and `movprfx` decisions are secondary risks because the regexes constrain exact setup.

## Test/Build Signals
The validation signal is a passing `check-function-bodies` scan over 42 functions. Expected instructions include `fmulx`, `fmov`, `mov`, `movprfx`, and `ptrue`.
