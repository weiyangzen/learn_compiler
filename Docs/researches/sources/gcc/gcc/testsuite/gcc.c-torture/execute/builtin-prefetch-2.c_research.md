# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtin-prefetch-2.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises GCC builtin semantics and optimizer lowering by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on simple_global, simple_file, simple_static_local, simple_local, simple_arg, expr_global, expr_local, main.

## Important APIs/Data Structures
Defined functions: simple_global, simple_file, simple_static_local, simple_local, simple_arg, expr_global, expr_local, main. Declared external or forward APIs: exit, __builtin_prefetch, simple_global, simple_file, simple_static_local, simple_local, simple_arg, expr_global, and 1 more. Key data structures: structs `S`. Global state and fixtures: glob_int, stat_int. GCC builtin entry points referenced directly: __builtin_prefetch.

## Control Flow
Execution starts in `main`. `main` dispatches to simple_global, simple_file, simple_static_local, simple_local, simple_arg, expr_global, expr_local before terminating through `return`, `exit`, or `abort`.

## Dependencies
It assumes external symbols such as exit, __builtin_prefetch, simple_global, simple_file, simple_static_local, simple_local, simple_arg, expr_global, and 1 more are provided by the harness, companion objects, or the C runtime. GCC-specific compiler support is required for __builtin_prefetch. Shared state is carried through globals including glob_int, stat_int.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. Calls to `exit(0)` are used as a pass path or as an early-out when a target cannot meaningfully exercise the scenario.
