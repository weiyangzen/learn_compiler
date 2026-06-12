# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/alloca-6.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `alloca-6.c`. It is driven by DejaGnu as a `run { target { { i?86-*-* x86_64-*-*` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as PR middle-end/45234. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are main. Scenario-shaping compiler options include -mincoming-stack-boundary=2 -mpreferred-stack-boundary=2.

## Important APIs/data structures
- Functions declared or defined in the file: main.
- File-scope objects or declaration anchors: z.
- GCC builtins referenced directly: __builtin_alloca, __builtin_strncpy, __builtin_strncmp.

## Control flow
Execution pressure flows through main. Visible statement structure includes 1 `if`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Direct header dependencies: "check.h". Builtin semantics matter for __builtin_alloca, __builtin_strncpy, __builtin_strncmp. Compiler configuration dependencies are selected with -mincoming-stack-boundary=2 -mpreferred-stack-boundary=2. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run { target { { i?86-*-* x86_64-*-*. `dg-additional-options` contributes -mincoming-stack-boundary=2 -mpreferred-stack-boundary=2. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/alloca-6.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 34 source lines, 585 bytes, 1 `dg-do` marker(s), 1 `dg-additional-options` marker(s), header/include coupling, builtin coverage, ABI stack-alignment coverage.
