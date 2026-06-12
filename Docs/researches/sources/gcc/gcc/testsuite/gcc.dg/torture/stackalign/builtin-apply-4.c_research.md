# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/builtin-apply-4.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `builtin-apply-4.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as PR tree-optimization/20076. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are abort, foo, bar, main. Scenario-shaping compiler options include -fgnu89-inline.

## Important APIs/data structures
- Functions declared or defined in the file: abort, foo, bar, main.
- `extern` contracts relied on from the harness or libc: abort.
- GCC builtins referenced directly: __builtin_return, __builtin_apply, __builtin_apply_args.

## Control flow
Execution pressure flows through abort, foo, bar, main. Visible statement structure includes 3 `if`, 2 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Builtin semantics matter for __builtin_return, __builtin_apply, __builtin_apply_args. The file expects companion definitions from the harness, runtime, or libc for abort. Target capability gating requires untyped_assembly. Compiler configuration dependencies are selected with -fgnu89-inline. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run. `dg-additional-options` contributes -fgnu89-inline. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/builtin-apply-4.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 32 source lines, 561 bytes, 1 `dg-do` marker(s), 1 `dg-additional-options` marker(s), 1 `dg-require-effective-target` marker(s), builtin coverage, ABI stack-alignment coverage.
