# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-81.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR tree-optimization/101397 - spurious warning writing to the result of stpcpy minus 1 Verify warnings for indexing into a pointer returned from stpncpy. The call stpncpy(S1, S2, N) returns the address of the copy of the first NUL is it exists or &S1[N] otherwise.
- The test models the return value of `stpncpy` as a bounded pointer range and then probes negative and positive indexes off that result.

## Important APIs/Data Structures
- Functions under test: test_stpncpy_from_ptr, test_stpncpy_from_a5, test_stpncpy_from_a7, test_stpncpy_from_a5_to_allocated.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 4 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=41).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.
- Each block computes a returned pointer range from `stpncpy`, then probes both negative and positive offsets to verify GCC tracks the returned interior pointer rather than just the destination base.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: char ax[], a3[3], a5[5], a7[7], a9[9], *s.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -Wno-stringop-truncation.
- Diagnostic expectations present: warning=41.
