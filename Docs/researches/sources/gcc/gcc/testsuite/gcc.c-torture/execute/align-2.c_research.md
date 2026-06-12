# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/align-2.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises ABI alignment, layout, and placement-sensitive accesses by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main.

## Important APIs/Data Structures
Defined functions: main. Declared external or forward APIs: abort. Key data structures: structs `a_short, a_int, b_int, a_float, b_float, a_double, b_double, c_double, and 6 more`.

## Control Flow
Execution starts in `main`. The function performs setup, runs the assertions inline, and exits or aborts on failure. Statement mix signals the shape of the scenario: if=28, for=1, return=1.

## Dependencies
It assumes external symbols such as abort are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`.

## Risks
Key risks include the main risk is optimizer drift: a small semantic mismatch in folding or lowering would flip the test from pass to abort.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
