# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/setjmp-2.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `setjmp-2.c`. It is driven by DejaGnu as a `run { target i?86-*-linux* i?86-*-gnu* x86_64-*-linux*` testcase with the compiler contract encoded in inline `dg-*` directives. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are segv_handler, is_addressable, main.

## Important APIs/data structures
- Functions declared or defined in the file: segv_handler, is_addressable, main.
- Macro fixtures or symbolic constants: NULL.
- GCC builtins referenced directly: __builtin_longjmp, __builtin_setjmp.

## Control flow
Execution pressure flows through segv_handler, is_addressable, main. Visible statement structure includes 1 `if`, 1 `while`, 2 `return`. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Direct header dependencies: <setjmp.h>, <signal.h>. Builtin semantics matter for __builtin_longjmp, __builtin_setjmp. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run { target i?86-*-linux* i?86-*-gnu* x86_64-*-linux*. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/setjmp-2.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 46 source lines, 896 bytes, 1 `dg-do` marker(s), header/include coupling, builtin coverage, ABI stack-alignment coverage.
