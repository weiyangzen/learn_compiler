# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dupq_s64.c

## Purpose
Validates the fixed-128-bit pattern duplication intrinsics in `dupq_s64.c` for `s64` elements. These tests check whether a repeated quad-lane pattern is encoded as a direct immediate move, a temporary vector plus `dup z?.q, ...[0]`, or a literal-pool load-and-replicate when the pattern is not cheaply materializable.

## Important APIs/data structures
Uses `svdupq_n_s64`, overloaded `svdupq_s64`, and `TEST_UNIFORM_Z`. The important data shape is a full 128-bit lane pattern supplied as separate scalar arguments that the compiler may recognize as a repeated subpattern or may need to spill to a constant pool.

## Control flow
Each wrapper function calls exactly one intrinsic. Simpler cases encode the repeated pattern directly into a SVE lane-sized move; medium-complexity cases build a NEON temporary with `movi`/`mov` and then duplicate its quad segment; the `pool` cases intentionally force a memory-backed `ld1rq*` form.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. These files depend on both SVE vector lowering and the constant-pool/NEON-temporary machinery used to represent a full 128-bit pattern.

## Integration points
They cover the ACLE family that duplicates a full quad-sized literal pattern rather than a scalar or a source lane. That makes them a bridge between immediate materialization, constant pool handling, and SVE quad replication.

## Risks
Pattern-recognition changes can legitimately move a case between immediate, temporary-vector, and pool-load strategies, so these tests intentionally lock down backend choices. Pool cases are especially useful because they detect when the compiler stops respecting the size/complexity threshold and emits a suboptimal sequence.

## Test/build signals
The GCC testsuite compiles each file and checks the emitted bodies against the comment regexes. No runtime path exists; all value comes from the assembly-shape signal.
