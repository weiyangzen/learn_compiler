# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/non-local-goto-4.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `non-local-goto-4.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are abort, exit, main. Scenario-shaping compiler options include stack_size.

## Important APIs/data structures
- Functions declared or defined in the file: abort, exit, main.
- `extern` contracts relied on from the harness or libc: abort, exit.
- Macro fixtures or symbolic constants: DEPTH.

## Control flow
Execution pressure flows through abort, exit, main. Visible statement structure includes 2 `if`, 1 `goto`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
The file expects companion definitions from the harness, runtime, or libc for abort, exit. Target capability gating requires nonlocal_goto, label_values, trampolines. Compiler configuration dependencies are selected with stack_size. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run. `dg-add-options` contributes stack_size. `dg-require-effective-target` appears 3 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/non-local-goto-4.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 38 source lines, 556 bytes, 1 `dg-do` marker(s), 1 `dg-add-options` marker(s), 3 `dg-require-effective-target` marker(s), ABI stack-alignment coverage.
