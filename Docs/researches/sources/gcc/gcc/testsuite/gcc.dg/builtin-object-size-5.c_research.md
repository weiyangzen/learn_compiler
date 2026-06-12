# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-5.c

## Purpose
Testsuite role: `compile { target i?86-*-linux* i?86-*-gnu* x86_64-*-linux*`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_malloc The test exercises object-size modes 0, 1, 2, 3. Defined functions: test1, test2, test3, test4, test5, test6, test7. Notable data/layout artifacts: typedefs size_t; macros N. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
The file is split into `test1` through `test7`, each shaping a heap allocation or object-size expression so the assembly should not retain `abort`. The companion `-main` file calls them with `N` and nearby sizes.

## Dependencies
Calls or references libc-style entry points such as abort. Harness dependencies: dg-options=-O2.

## Integration Points
It integrates with the separate `builtin-dynamic-object-size-5-main.c` style of split driver testing and with assembler scanning, so middle-end folding must remove failure paths before final code generation.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile { target i?86-*-linux* i?86-*-gnu* x86_64-*-linux*. Key options: -O2. Final checks: scan-assembler-not "abort".
