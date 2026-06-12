# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-12.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Copyright (C) 2003 Free Software Foundation. Verify that all the malloc-like __builtin_ allocation functions are recognized by the compiler. Written by Roger Sayle, 12th April 2003.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_calloc`, `__builtin_malloc`, `__builtin_strdup`. Important types or aggregates: `size_t`.

## Control Flow
Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-ansi`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_calloc`, `__builtin_malloc`, `__builtin_strdup`. DejaGnu `dg-final` checks (`scan-assembler-not "__builtin_"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options `-ansi`. Inline expectations record 0 warnings, 0 errors, 1 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 1 `dg-final` post-checks are embedded in the source.
