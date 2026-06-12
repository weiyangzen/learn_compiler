# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-55.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: No descriptive banner beyond DejaGnu directives.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_lceil`, `__builtin_lceilf`, `__builtin_lceill`, `__builtin_lfloor`, `__builtin_lfloorf`, `__builtin_lfloorl`, `__builtin_llceil`, `__builtin_llceilf`, `__builtin_llceill`, `__builtin_llfloor`, and 2 more. Locally defined functions that encode the testcase: `test`, `testf`, `testl`, `main`.

## Control Flow
Execution centers on `main`, which performs direct result checks and usually calls `abort` or a sentinel failure hook on mismatch. The `dg-do link` mode means success depends on compile-time folding and symbol resolution being strong enough that the final link matches the test's expectations.

## Dependencies
Source-level dependencies are `"builtins-config.h"`. DejaGnu drives it with option sets such as `-O2 -ffast-math`. `builtins-config.h` gates expectations on target runtime availability, so this testcase depends on target macros matching GCC's builtin enablement assumptions.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_lceil`, `__builtin_lceilf`, `__builtin_lceill`, `__builtin_lfloor`, `__builtin_lfloorf`, `__builtin_lfloorl`, `__builtin_llceil`, `__builtin_llceilf`, and 4 more. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
Runtime-library feature mismatches can produce target-specific false failures unless the config header stays aligned with backend capability macros.

## Test/Build Signals
Harness mode is `link` with options `-O2 -ffast-math`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
