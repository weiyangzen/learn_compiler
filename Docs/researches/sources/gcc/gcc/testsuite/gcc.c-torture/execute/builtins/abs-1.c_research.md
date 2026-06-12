# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/abs-1.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises builtin folding, fortified wrapper lowering, and libc call substitution by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main_test. The leading comment records extra intent: Test for -fno-builtin-FUNCTION..

## Important APIs/Data Structures
Defined functions: main_test. Declared external or forward APIs: abs, labs, abort. Global state and fixtures: abs_called.

## Control Flow
The file exposes `main_test` rather than its own process entry point. The shared builtins harness in `builtins/lib/main.c` is expected to call it, after which local helper routines execute the actual assertions. Statement mix signals the shape of the scenario: if=3, for=1.

## Dependencies
It assumes external symbols such as abs, labs, abort are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort. Shared state is carried through globals including abs_called.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Its specific hook is the shared builtins driver, which calls `main_test()` from `builtins/lib/main.c`.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The file expects the shared builtins driver object to provide `main` and invoke `main_test`. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
