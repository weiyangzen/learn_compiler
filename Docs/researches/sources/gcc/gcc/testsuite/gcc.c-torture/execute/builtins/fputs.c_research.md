# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/fputs.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises builtin folding, fortified wrapper lowering, and libc call substitution by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main_test. The leading comment records extra intent: Not all systems have fputs_unlocked.  See fputs-lib.c..

## Important APIs/Data Structures
Defined functions: main_test. Declared external or forward APIs: abort, int, fputs, __builtin_fputs, __builtin_fputc, __builtin_fwrite, fputs_unlocked, __builtin_fputs_unlocked. Macros shaping the test surface: _GNU_SOURCE. Global state and fixtures: i. GCC builtin entry points referenced directly: __builtin_fputs, __builtin_fputc, __builtin_fwrite, __builtin_fputs_unlocked. Direct textual dependencies via `#include`: <stdio.h>.

## Control Flow
The file exposes `main_test` rather than its own process entry point. The shared builtins harness in `builtins/lib/main.c` is expected to call it, after which local helper routines execute the actual assertions. Statement mix signals the shape of the scenario: if=5.

## Dependencies
It textually depends on <stdio.h>. It assumes external symbols such as abort, int, fputs, __builtin_fputs, __builtin_fputc, __builtin_fwrite, fputs_unlocked, __builtin_fputs_unlocked are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort. GCC-specific compiler support is required for __builtin_fputs, __builtin_fputc, __builtin_fwrite, __builtin_fputs_unlocked. Shared state is carried through globals including i.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Its specific hook is the shared builtins driver, which calls `main_test()` from `builtins/lib/main.c`.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The file expects the shared builtins driver object to provide `main` and invoke `main_test`. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
