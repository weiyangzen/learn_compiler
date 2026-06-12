# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/stpncpy-chk.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises builtin folding, fortified wrapper lowering, and libc call substitution by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on test1, test2, test3, test4, main_test.

## Important APIs/Data Structures
Defined functions: test1, test2, test3, test4, main_test. Declared external or forward APIs: abort, strlen, memcmp, strcmp, strncmp, memset, stpncpy, __builtin_object_size, and 5 more. Key data structures: typedefs `size_t`, structs `A`. Global state and fixtures: l1, i. GCC builtin entry points referenced directly: __builtin_stpncpy, __builtin_alloca, __builtin_object_size, __builtin_setjmp. Compiler attributes influencing layout or optimization: noinline. Direct textual dependencies via `#include`: "chk.h".

## Control Flow
The file exposes `main_test` rather than its own process entry point. The shared builtins harness in `builtins/lib/main.c` is expected to call it, after which local helper routines execute the actual assertions. Local call relationships include `main_test` -> test1, test2, test3, test4. Statement mix signals the shape of the scenario: if=48, else=6, for=3, return=2.

## Dependencies
It textually depends on "chk.h". It assumes external symbols such as abort, strlen, memcmp, strcmp, strncmp, memset, stpncpy, __builtin_object_size, and 5 more are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort, memcmp, memcpy, memset, strcmp, strlen. GCC-specific compiler support is required for __builtin_stpncpy, __builtin_alloca, __builtin_object_size, __builtin_setjmp. Shared state is carried through globals including l1, i.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Its specific hook is the shared builtins driver, which calls `main_test()` from `builtins/lib/main.c`. Several behaviors are intentionally optimization-sensitive and expect different lowering when `__OPTIMIZE__` is defined.

## Risks
Key risks include stack layout and nonlocal control flow make optimizer and calling-convention interactions more fragile; the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage; volatile guards are being used to block constant propagation, so over-aggressive optimization would change the intended signal.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The file expects the shared builtins driver object to provide `main` and invoke `main_test`. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
