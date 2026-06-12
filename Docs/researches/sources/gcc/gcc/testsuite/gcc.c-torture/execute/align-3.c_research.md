# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/align-3.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises ABI alignment, layout, and placement-sensitive accesses by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on func, main.

## Important APIs/Data Structures
Defined functions: func, main. Declared external or forward APIs: abort, func. Compiler attributes influencing layout or optimization: aligned(256.

## Control Flow
Execution starts in `main`. The function performs setup, runs the assertions inline, and exits or aborts on failure. Statement mix signals the shape of the scenario: if=2, return=1.

## Dependencies
It assumes external symbols such as abort, func are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Harness directives further constrain execution with dg-skip-if=small alignment" { pdp11-*-*.

## Risks
Key risks include alignment expectations are ABI-sensitive and can break on targets with unusual maximum alignment.

## Test/Build Signals
DejaGNU directives present in source: dg-skip-if=small alignment" { pdp11-*-*. The translation unit provides its own `main`, which is a direct build signal that it can run standalone inside the harness. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
