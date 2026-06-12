# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cmpne_wide_s16.c

## Purpose
This file verifies that AArch64 SVE ACLE not-equal comparison intrinsics for widened 64-bit right-hand operands lower to the expected compare instruction forms for both vector and scalar operands.

## Important APIs/data structures
Macro harnesses: `TEST_COMPARE_DUAL_Z`, `TEST_COMPARE_ZX`, `TEST_COMPARE_Z`.
ACLE entry points: `svcmpne_wide_s16`, `svcmpne_wide`, `svcmpne_wide_n_s16`.
Type surface: `svint16_t`, `svint64_t`, `int64_t`.

## Control flow
The file is organized as compile-time wrappers rather than executable control flow. It starts with vector-vector comparisons under tied and untied predicate usage, then moves to scalar-source cases. The scalar cases intentionally cross immediate-encoding boundaries so the test can distinguish direct compare-immediate forms from values that must be materialized in temporary vector registers. Because this is a `wide` variant, the right-hand operand is also checked in widened 64-bit form, either as a vector or as a scalar moved into a vector register.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file sits at the integration boundary between ACLE builtin resolution and AArch64 SVE backend instruction selection. It also checks that the overloaded intrinsic spellings and the type-specific spellings converge on the same final compare pattern.

## Risks
The main regression surface is scalar-operand handling and immediate encoding, because the vector-vector compare itself is symmetric and several regexes intentionally accept either operand order. The scalar cases are important because boundary values can flip the lowering between direct immediate compares and synthesized temporary vectors. Wide variants also depend on correct cross-width operand legalization from the narrow left-hand vector to the widened 64-bit right-hand operand.

## Test/build signals
Expected assembly signals include `cmpne`, `mov` plus a trailing `ret` in every wrapper. Scalar-value coverage explicitly includes `0`, `1`, `15`, `16`, `-1`, `-16`, `-17` so immediate-encoding boundaries stay observable during compilation.
