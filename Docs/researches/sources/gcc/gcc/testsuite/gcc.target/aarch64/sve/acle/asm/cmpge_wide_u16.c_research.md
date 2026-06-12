# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cmpge_wide_u16.c

## Purpose
This file verifies that AArch64 SVE ACLE greater-than-or-equal comparison intrinsics for widened 64-bit right-hand operands lower to the expected compare instruction forms for both vector and scalar operands.

## Important APIs/data structures
Macro harnesses: `TEST_COMPARE_DUAL_Z`, `TEST_COMPARE_ZX`, `TEST_COMPARE_Z`.
ACLE entry points: `svcmpge_wide_u16`, `svcmpge_wide`, `svcmpge_wide_n_u16`.
Type surface: `svuint16_t`, `svuint64_t`, `uint64_t`.

## Control flow
The file is organized as compile-time wrappers rather than executable control flow. It starts with vector-vector comparisons under tied and untied predicate usage, then moves to scalar-source cases. The scalar cases intentionally cross immediate-encoding boundaries so the test can distinguish direct compare-immediate forms from values that must be materialized in temporary vector registers. Because this is a `wide` variant, the right-hand operand is also checked in widened 64-bit form, either as a vector or as a scalar moved into a vector register.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file sits at the integration boundary between ACLE builtin resolution and AArch64 SVE backend instruction selection. It also checks that the overloaded intrinsic spellings and the type-specific spellings converge on the same final compare pattern.

## Risks
The largest regression surface is opcode aliasing and operand reversal, because the regexes often accept either the direct mnemonic or the logically equivalent reversed compare form. The scalar cases are important because boundary values can flip the lowering between direct immediate compares and synthesized temporary vectors. Wide variants also depend on correct cross-width operand legalization from the narrow left-hand vector to the widened 64-bit right-hand operand.

## Test/build signals
Expected assembly signals include `cmpge`, `cmphs`, `mov` plus a trailing `ret` in every wrapper. Scalar-value coverage explicitly includes `0`, `1`, `15`, `16`, `127`, `128`, `-1` so immediate-encoding boundaries stay observable during compilation.
