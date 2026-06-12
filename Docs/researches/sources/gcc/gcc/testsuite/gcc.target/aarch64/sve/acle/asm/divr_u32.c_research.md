# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/divr_u32.c

## Purpose
This file checks reverse integer division for `svdivr_u32_*` and `svdivr_n_u32_*` on `svuint32_t`. It ensures GCC preserves reverse-divide intent in merge, zeroing, and `x` forms while still allowing the backend to substitute commuted direct-divide sequences when that is the best implementation.

## Important APIs/Data Structures
The main ingredients are `svuint32_t` vectors, scalar divisors of type `uint32_t`, and the `TEST_UNIFORM_Z` or `TEST_UNIFORM_ZX` helper macros. The file uses both vector and scalar or immediate divisors so it can test pure reverse divide as well as scalar-to-vector materialization under predication.

## Control Flow
The tests are grouped by predication mode. Each mode covers tied and untied vector/vector reverse divide, scalar-divisor reverse divide, and several immediate constants. Untied zeroing and `x` variants often allow either a native reverse-divide instruction or a commuted direct-divide sequence, which makes the file a good probe of backend operand-rewrite logic.

## Dependencies
The source includes `test_sve_acle.h` and uses `check-function-bodies` to validate assembly output. No additional architecture flags are requested.

## Integration Points
This file connects ACLE reverse-divide builtins to AArch64 SVE instruction selection, predication lowering, and scalar materialization. It is the integer mirror of the reverse floating divide tests and helps catch regressions where reverse orientation is lost too early.

## Risks
The highest risk area is commutation: the backend may legitimately rewrite reverse divide into direct divide, but it must do so without breaking predication or tied-register assumptions. Scalar constants like `-1` or `2` can also trigger alternative optimized forms, making the exact boundary between expected flexibility and a real regression important.

## Test/Build Signals
The key signal is the final body match, with several comments intentionally written to accept multiple legal sequences. Failures in this family usually point to a specific predication form or operand-orientation regression.

