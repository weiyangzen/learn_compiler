# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-align-4.c

## Purpose
Exercises C11 alignment syntax and semantics, including `_Alignas`, `_Alignof`, declarations, and conformance diagnostics. File banner: Test C11 alignment support. Test reducing alignment (assumes there are at least some alignment constraints).

## Important APIs/Data Structures
The file is intentionally minimal; its important API surface is the declaration or expression form being compiled.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
Source-level dependencies are `<stddef.h>`. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift. The embedded skip logic documents at least one known target exception, which means portability is already constrained.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 1 errors, 0 final scans, and 1 skip directives. 0 expected warning annotations, 1 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
