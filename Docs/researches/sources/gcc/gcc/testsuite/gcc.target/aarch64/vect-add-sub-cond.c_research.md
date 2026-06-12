# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-add-sub-cond.c

## Purpose
- conditional vector add/sub codegen coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Assembler patterns/oracles: \tand\t; \tld\[^\t\]*\t\[wx\]; \tst\[^\t\]*\t\[wx\]; \tldr\tq; \tstr\tq.
- Local macros shape the test surface: COUNT1, COUNT2, COUNT3, COUNT4, COND1, COND2, COND3, COND4, COND5, TEST_LT.

## Control Flow
- The source contains 5 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 2 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2 -ftree-vectorize".
- Target feature gating is explicit via `#pragma GCC target`: +nosve.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Feature gating assumes a non-SVE code path; target-default changes could invalidate the intended backend path.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2 -ftree-vectorize".
- Assembler/body expectations: `\tand\t`; `\tld\[^\t\]*\t\[wx\]`; `\tst\[^\t\]*\t\[wx\]`; `\tldr\tq`; `\tstr\tq`.
- Negative codegen checks: `\tand\t` must not appear; `\tld\[^\t\]*\t\[wx\]` must not appear; `\tst\[^\t\]*\t\[wx\]` must not appear.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
