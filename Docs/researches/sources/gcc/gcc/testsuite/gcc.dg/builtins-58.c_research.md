# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-58.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_pow`. Locally defined functions that encode the testcase: `test1`, `test2`, `test3a`, `test3b`, `test4`.

## Control Flow
Control flow is organized through helper routines such as `test1`, `test2`, `test3a`, `test3b`, `test4` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior. Post-pass validation also inspects generated output, so control flow includes DejaGnu scans over assembly or dumps after compilation completes.

## Dependencies
Source-level dependencies are `"builtins-config.h"`. DejaGnu drives it with option sets such as `-O -ffast-math -std=c99 -fno-ident`. `builtins-config.h` gates expectations on target runtime availability, so this testcase depends on target macros matching GCC's builtin enablement assumptions.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_pow`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Artifact scans can become brittle across targets or optimization pipeline changes even when semantics are still correct. Runtime-library feature mismatches can produce target-specific false failures unless the config header stays aligned with backend capability macros.

## Test/Build Signals
Harness mode is `compile` with options `-O -ffast-math -std=c99 -fno-ident`. Inline expectations record 0 warnings, 0 errors, 1 final scans, and 0 skip directives. 0 expected warning annotations, 0 expected error annotations, and 1 `dg-final` post-checks are embedded in the source.
