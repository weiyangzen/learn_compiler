# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-1.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Copyright (C) 2002, 2003 Free Software Foundation. Verify that all the __builtin_ math functions are recognized by the compiler. Written by Roger Sayle, 11th July 2002.

## Important APIs/Data Structures
Key macros: `FPTEST0`, `FPTEST1`, `FPTEST1ARG`, `FPTEST2ARG1`, `FPTEST2ARG2`, `FPTEST2ARG2_REENT`, `FPTEST2FPP2`, `FPTEST1RET`, and 7 more.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as ``.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. DejaGnu `dg-final` checks (`scan-assembler-not "__builtin_"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift. Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options ``. Inline expectations record 1 warnings, 0 errors, 1 final scans, and 0 skip directives. 1 expected warning annotations, 0 expected error annotations, and 1 `dg-final` post-checks are embedded in the source.
