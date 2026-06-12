# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-61.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_cexp`, `__builtin_exp`. Locally defined functions that encode the testcase: `test1`, `test2`, `test3`, `test4`.

## Control Flow
Control flow is organized through helper routines such as `test1`, `test2`, `test3`, `test4` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O -ffast-math -fdump-tree-optimized`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_cexp`, `__builtin_exp`. DejaGnu `dg-final` checks (`scan-tree-dump "cexpi" "optimized"`, `scan-tree-dump "sin" "optimized"`, `scan-tree-dump "cos" "optimized"`, `scan-tree-dump "return 0.0" "optimized"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `compile` with options `-O -ffast-math -fdump-tree-optimized`. Inline expectations record 0 warnings, 0 errors, 4 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 4 `dg-final` post-checks are embedded in the source.
