# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cmpne_u32.c

## Purpose
This file verifies that AArch64 SVE ACLE not-equal comparison intrinsics for unsigned 32-bit lanes lower to the expected compare instruction forms for both vector and scalar operands.

## Important APIs/data structures
Macro harnesses: `TEST_COMPARE_Z`, `TEST_COMPARE_ZX`.
ACLE entry points: `svcmpne_u32`, `svcmpne`, `svcmpne_n_u32`.
Type surface: `svuint32_t`, `uint32_t`.

## Control flow
The file is organized as compile-time wrappers rather than executable control flow. It starts with vector-vector comparisons under tied and untied predicate usage, then moves to scalar-source cases. The scalar cases intentionally cross immediate-encoding boundaries so the test can distinguish direct compare-immediate forms from values that must be materialized in temporary vector registers.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file sits at the integration boundary between ACLE builtin resolution and AArch64 SVE backend instruction selection. It also checks that the overloaded intrinsic spellings and the type-specific spellings converge on the same final compare pattern.

## Risks
The main regression surface is scalar-operand handling and immediate encoding, because the vector-vector compare itself is symmetric and several regexes intentionally accept either operand order. The scalar cases are important because boundary values can flip the lowering between direct immediate compares and synthesized temporary vectors.

## Test/build signals
Expected assembly signals include `cmpne`, `mov` plus a trailing `ret` in every wrapper. Scalar-value coverage explicitly includes `0`, `1`, `15`, `16`, `-1`, `-16`, `-17` so immediate-encoding boundaries stay observable during compilation.
