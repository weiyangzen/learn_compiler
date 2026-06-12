# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-61.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/94940 - spurious -Warray-bounds for a zero length array member of union

## Important APIs/Data Structures
- Functions under test: test_ua3_ua0_a0, test_ua3_ua0_a1, test_ua3_ua0_a2, test_ua2_ua3, test_sua2_sua0, test_sua2_sua0_ptr, test_susa3_sua0, test_susa3_sua0_ptr, test_susa3_sua1, test_susa3_sua2, test_susi3_susi0.
- Data structures: union Ua3_a0, union int, union Ua2_a3, struct SUa2_a0, union Ua2_a0, struct SUSa3_a0, union USa3_a0.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 11 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=23; bogus=6).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: int n; union Ua3_a0 { int a3[3]; union Ua2_a3 { int a2[2]; struct SUa2_a0 { union Ua2_a0 { int a2[2]; struct SUSa3_a0 { union USa3_a0 { struct { int a3[3]; struct { union { struct { int a3[3].
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: warning=23, bogus=6.
