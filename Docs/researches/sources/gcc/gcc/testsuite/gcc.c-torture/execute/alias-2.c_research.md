# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/alias-2.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises aliasing, type punning, and optimizer visibility of memory accesses by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main.

## Important APIs/Data Structures
Defined functions: main. Global state and fixtures: off. GCC builtin entry points referenced directly: __builtin_abort. Compiler attributes influencing layout or optimization: alias("a".

## Control Flow
Execution starts in `main`. The function performs setup, runs the assertions inline, and exits or aborts on failure. Statement mix signals the shape of the scenario: if=2, return=1.

## Dependencies
GCC-specific compiler support is required for __builtin_abort. Shared state is carried through globals including off.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Harness directives further constrain execution with dg-skip-if=BSS alias" { powerpc-ibm-aix*.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
DejaGNU directives present in source: dg-skip-if=BSS alias" { powerpc-ibm-aix*. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
