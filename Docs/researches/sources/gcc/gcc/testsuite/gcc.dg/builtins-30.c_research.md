# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-30.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: A built-in function may be overridden by an old-style definition specifying too few arguments...

## Important APIs/Data Structures
Key macros: `UNUSED`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=gnu17 -Wall -Wshadow -fshow-column`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-std=gnu17 -Wall -Wshadow -fshow-column`. Inline expectations record 5 warnings, 0 errors, 0 final scans, and 0 skip directives. 5 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
