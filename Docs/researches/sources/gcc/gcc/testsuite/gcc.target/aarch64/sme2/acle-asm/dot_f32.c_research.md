# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/dot_f32.c

## Purpose
This file validates vector dot-product intrinsics such as `svdot_f32_f16`, `svdot`, checking that the non-lane ACLE forms map to `fdot` with correct handling of accumulator aliasing.

## Important APIs/Data Structures
- Macro harness: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`.
- ACLE intrinsics exercised: `svdot_f32_f16`, `svdot`.
- Key vector/scalar types visible in the file: `svfloat32_t`, `svfloat16_t`.
- Expected AArch64 instruction forms: `fdot`.

## Control Flow
The generated functions are straight-line wrappers around a single intrinsic call. The sequence of tests covers accumulator tied-to-destination, tied-to-left operand, tied-to-right operand, and fully untied forms so that the expected `movprfx` or move scaffolding is encoded in the assembly patterns.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.

## Risks
- These tests are especially sensitive to alias analysis in the instruction selector; a regression can still compute the same value while emitting the wrong prefix/move sequence.
- Because there is no runtime execution, only code shape is checked here.
- Alias-sensitive dot-product tests rely on prefix and move placement, so harmless-looking scheduler or register-allocation changes can still violate the required assembly contract.

## Test/Build Signals
- Build gating present in-file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- The file emits 4 checked wrapper functions through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`.
- Primary assembly mnemonics under test: `fdot`.
- Scenario coverage spans tied and untied accumulators so the required prefix or move strategy is part of the contract.
