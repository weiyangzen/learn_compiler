# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/strcat.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises builtin folding, fortified wrapper lowering, and libc call substitution by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main_test.

## Important APIs/Data Structures
Defined functions: main_test. Declared external or forward APIs: abort, memcmp, RESET_DST_WITH, strcat. Macros shaping the test surface: RESET_DST_WITH. Key data structures: typedefs `size_t`. Global state and fixtures: inside_main. GCC builtin entry points referenced directly: __builtin_strcat.

## Control Flow
The file exposes `main_test` rather than its own process entry point. The shared builtins harness in `builtins/lib/main.c` is expected to call it, after which local helper routines execute the actual assertions. Statement mix signals the shape of the scenario: if=11, while=1.

## Dependencies
It assumes external symbols such as abort, memcmp, RESET_DST_WITH, strcat are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort, memcmp, memset, strcpy, strcat. GCC-specific compiler support is required for __builtin_strcat. Shared state is carried through globals including inside_main.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Its specific hook is the shared builtins driver, which calls `main_test()` from `builtins/lib/main.c`. The source also contains target- or relocation-model-specific conditionals, so some expectations vary by backend and code model.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The file expects the shared builtins driver object to provide `main` and invoke `main_test`. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
