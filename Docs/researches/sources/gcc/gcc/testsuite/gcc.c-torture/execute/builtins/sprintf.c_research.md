# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/sprintf.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises builtin folding, fortified wrapper lowering, and libc call substitution by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on test1, test2, test3, test4, test5, main_test.

## Important APIs/Data Structures
Defined functions: test1, test2, test3, test4, test5, main_test. Declared external or forward APIs: abort, sprintf, memcmp, memset, test1, test3, test5. Key data structures: typedefs `size_t`.

## Control Flow
The file exposes `main_test` rather than its own process entry point. The shared builtins harness in `builtins/lib/main.c` is expected to call it, after which local helper routines execute the actual assertions. Local call relationships include `main_test` -> test1, test2, test3, test4, test5. Statement mix signals the shape of the scenario: if=7, return=3.

## Dependencies
It assumes external symbols such as abort, sprintf, memcmp, memset, test1, test3, test5 are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort, memcmp, memset, sprintf.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Its specific hook is the shared builtins driver, which calls `main_test()` from `builtins/lib/main.c`.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The file expects the shared builtins driver object to provide `main` and invoke `main_test`. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
