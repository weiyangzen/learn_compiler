# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-2.c

## Purpose
This test verifies that `-Waddress` warns when the address of a non-weak object is compared against null, including through a `NULL` macro.

## Important APIs/data structures
- `#define NULL ((void *) 0)` defines the null macro used in one case.
- Global `int i;` supplies a normal object with a non-null address.
- Functions `f0`, `f1`, and `f2` compare `&i` to `0`, `(void *)0`, and `NULL`, each annotated with expected warnings.

## Control flow
Each function consists of a single return statement evaluating an address-vs-null comparison. The point is compile-time diagnosis, not runtime branching.

## Dependencies
The test depends only on GCC's warning machinery and DejaGnu directive parsing; no headers or runtime support are needed.

## Integration points
The file belongs to the shared C/C++ warning tests and targets a previously missing null-comparison warning path. It complements the more elaborate `Waddress-*` cases by focusing on the simplest object-address pattern.

## Risks
The warning relies on GCC correctly reasoning that the address of an ordinary object cannot be null. If weak symbols, special storage classes, or macro handling bleed into this case, the diagnostic could be suppressed incorrectly.

## Test/build signals
The build signal is successful compilation with three emitted `-Waddress` diagnostics matching the annotations. No runtime test is performed.
