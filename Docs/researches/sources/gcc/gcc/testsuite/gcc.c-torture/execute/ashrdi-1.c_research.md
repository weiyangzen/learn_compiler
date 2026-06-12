# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/ashrdi-1.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises integer arithmetic, shifts, and code-generation corner cases by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on variable_shift, constant_shift, main.

## Important APIs/Data Structures
Defined functions: variable_shift, constant_shift, main. Declared external or forward APIs: abort, exit. Macros shaping the test surface: BITS. Direct textual dependencies via `#include`: <limits.h>.

## Control Flow
Execution starts in `main`. `main` dispatches to variable_shift, constant_shift before terminating through `return`, `exit`, or `abort`. Statement mix signals the shape of the scenario: if=6, else=1, for=4, switch=1, case=65, return=2.

## Dependencies
It textually depends on <limits.h>. It assumes external symbols such as abort, exit are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`.

## Risks
Key risks include the main risk is optimizer drift: a small semantic mismatch in folding or lowering would flip the test from pass to abort.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic. Calls to `exit(0)` are used as a pass path or as an early-out when a target cannot meaningfully exercise the scenario.
