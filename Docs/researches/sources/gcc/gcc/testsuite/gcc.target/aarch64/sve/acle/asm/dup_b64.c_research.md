# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_b64.c

## Purpose
Checks predicate duplication helpers for `dup_b64.c`. The file verifies how scalar truthy/falsy inputs to `svdup_n_b64` and overloaded `svdup_b64` become all-false, all-true, or length-derived predicate patterns at the requested granularity (`doublewords`).

## Important APIs/data structures
Uses `svdup_n_b64` and `svdup_b64` through `TEST_UNIFORM_P` and `TEST_UNIFORM_PS`. The key data structure is `svbool_t`, whose lane interpretation changes with the predicate element width even though the storage type stays constant.

## Control flow
There are three focused cases: constant false, constant true, and a scalar argument coming from `x0`. The comments specify whether the compiler should emit `pfalse`, `ptrue`, or a `whilelo` sequence that derives the active-lane count from the scalar input.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. These files also include `<stdbool.h>` because the scalar duplication source is a `bool` in the `TEST_UNIFORM_PS` signature.

## Integration points
They validate the predicate-creation side of the ACLE SVE API rather than vector data movement, ensuring the front end and backend agree on how boolean duplication maps onto predicate instructions.

## Risks
A regression here would usually mean the compiler stopped recognizing constant booleans as pure `ptrue`/`pfalse`, or it changed the scalar-to-predicate lowering sequence. Predicate-width mismatches are easy to miss in higher-level tests, so these width-specific asm checks are important.

## Test/build signals
Compile-only DejaGNU test. Success requires a clean assembly regex match for the three generated functions in each file.
