# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-47.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `main`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. `dg-do run` adds an execution-time oracle, so GCC must both lower the feature correctly and preserve semantics through optimization. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O -ffast-math -fdump-tree-optimized`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. DejaGnu `dg-final` checks (`scan-tree-dump-times "sqrt" 0 "optimized"`, `scan-tree-dump-times "pow" 0 "optimized"`) tie the testcase to a specific post-compilation artifact or optimization result.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct.

## Test/Build Signals
Harness mode is `run` with options `-O -ffast-math -fdump-tree-optimized`. Inline expectations record 0 warnings, 0 errors, 2 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 2 `dg-final` post-checks are embedded in the source.
