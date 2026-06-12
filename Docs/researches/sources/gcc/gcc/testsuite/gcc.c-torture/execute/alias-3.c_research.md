# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/alias-3.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises aliasing, type punning, and optimizer visibility of memory accesses by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on inc, main.

## Important APIs/Data Structures
Defined functions: inc, main. Declared external or forward APIs: inc. Global state and fixtures: a. GCC builtin entry points referenced directly: __builtin_abort. Compiler attributes influencing layout or optimization: alias("a", noinline.

## Control Flow
Execution starts in `main`. `main` dispatches to inc before terminating through `return`, `exit`, or `abort`. Statement mix signals the shape of the scenario: if=2, return=1.

## Dependencies
It assumes external symbols such as inc are provided by the harness, companion objects, or the C runtime. GCC-specific compiler support is required for __builtin_abort. Shared state is carried through globals including a.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Harness directives further constrain execution with dg-skip-if={ powerpc-ibm-aix*.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
DejaGNU directives present in source: dg-skip-if={ powerpc-ibm-aix*. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
