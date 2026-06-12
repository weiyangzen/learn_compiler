# Research: sources/gcc/gcc/testsuite/c-c++-common/Walloca-larger-than.c

## Purpose
This regression test checks that `-Walloca-larger-than=128` still warns at `-O0` when constant-size `alloca` calls exceed the configured threshold.

## Important APIs/data structures
- `typedef __SIZE_TYPE__ size_t;` and a prototype for `void *alloca(size_t);` avoid standard-header dependence.
- `sink(void *)` consumes the returned pointer so the calls are not trivially unused.
- `warn_alloca_too_large()` calls `alloca` with sizes `1`, `128`, `129`, and `1024`, with warnings expected only for the last two.
- DejaGnu options force `-O0 -Wall -Walloca-larger-than=128`.

## Control flow
The function performs four `sink(alloca(...))` calls in sequence. The test relies on compile-time constant evaluation of the sizes, not on runtime stack behavior.

## Dependencies
It depends on GCC's `alloca` size-warning implementation working even without optimization and on the DejaGnu diagnostic matcher. No runtime library is needed because the file is compile-only.

## Integration points
This test sits in the middle-end warning space rather than language front-end diagnostics. It guards against regressions where warning logic was previously optimization-dependent and therefore missed obvious constant sizes at `-O0`.

## Risks
If warning analysis becomes tied to later optimization or folding phases again, the `129` and `1024` cases could stop warning. Conversely, over-aggressive range reasoning could start warning on threshold-equal or nonconstant cases.

## Test/build signals
Successful compilation requires no warnings on sizes `1` and `128` and `-Walloca-larger-than` diagnostics on `129` and `1024`. There is no runtime execution phase.
