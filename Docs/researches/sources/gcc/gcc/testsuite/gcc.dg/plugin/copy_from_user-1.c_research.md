# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/copy_from_user-1.c

## Purpose
Exercises the kernel known-function plugin behavior from the C side, checking that successful bounded copies suppress bogus uninitialized-value reports.

## Important APIs/Data Structures
- Key callable symbols: `copy_from_user`, `parse_command`, `test_2`.
- Relevant macros/directives: `__user`, `EFAULT`, `EINVAL`.

## Control Flow
The first function checks bounds, calls `copy_from_user`, and only reads from the destination buffer on the success path. The second function omits the return-value check so the analyzer has to model a less trustworthy copy outcome.

## Dependencies
- Key harness options: `-fanalyzer`.
- Harness prerequisites: `/* { dg-require-effective-target analyzer } */`.

## Integration Points
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 4 bogus checks.
