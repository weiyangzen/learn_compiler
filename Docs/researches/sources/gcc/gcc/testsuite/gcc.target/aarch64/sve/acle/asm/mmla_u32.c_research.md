# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mmla_u32.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for `svmmla_u32` and overloaded `svmmla`. It checks that matrix multiply-accumulate operations lower to `ummla` when the target configuration enables the required architectural extension via `-march=armv8.2-a+sve+i8mm`.

## Important APIs/Data Structures
The only computational entry points are `svmmla_u32` and overloaded `svmmla`, wrapped by `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`. The key accumulator/result type is `svuint32_t`, with operand vectors supplied through fixed `z` registers chosen by the harness in `test_sve_acle.h`.

## Control Flow
Each file contains only four straight-line wrappers: `tied1`, `tied2`, `tied3`, and `untied`. `TEST_DUAL_Z` covers the ordinary accumulator-in-destination case, while `TEST_DUAL_Z_REV` forces the accumulator into a non-destination argument so GCC must preserve it before issuing the matrix instruction.

## Dependencies
The source depends on `test_sve_acle.h` for wrapper generation and ACLE declarations, plus DejaGnu gating via `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`, `{ dg-require-effective-target aarch64_asm_i8mm_ok }`, `{ dg-additional-options "-march=armv8.2-a+sve+i8mm" }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`. Those directives are substantive because they skip unsupported modes, require the relevant effective target, and add the exact `-march` feature needed for the instruction under test.

## Integration Points
These files tie together ACLE feature-gated intrinsics, GCC target-option plumbing, effective-target checks, and final assembly-body matching. They are narrow but important integration tests for both instruction enablement and accumulator preservation.

## Risks
The biggest risk is feature gating drift: if the effective-target logic, streaming-mode restrictions, or `-march` handling changes, the file can stop reaching the intended backend path. Within code generation, the fragile point is correct preservation of the accumulator in the reversed/tied cases around `ummla`.

## Test/Build Signals
The primary signal is `check-function-bodies` over 4 wrappers. Successful execution also depends on the top-of-file effective-target and `-march` directives being honored by the testsuite driver.

