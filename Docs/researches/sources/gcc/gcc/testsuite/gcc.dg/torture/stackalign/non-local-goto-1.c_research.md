# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/non-local-goto-1.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `non-local-goto-1.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are abort, foo, bar, execute, main.

## Important APIs/data structures
- Functions declared or defined in the file: abort, foo, bar, execute, main.
- `extern` contracts relied on from the harness or libc: abort.
- File-scope objects or declaration anchors: global.
- GCC attributes that materially shape the testcase: noinline.

## Control flow
Execution pressure flows through abort, foo, bar, execute, main. Visible statement structure includes 3 `if`, 1 `while`, 1 `goto`, 3 `return`. The source contains an explicit non-terminating loop, typically to keep an optimizer-sensitive path alive after earlier side effects. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Attribute parsing and propagation matter via noinline. The file expects companion definitions from the harness, runtime, or libc for abort. Target capability gating requires nonlocal_goto. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/non-local-goto-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 56 source lines, 589 bytes, 1 `dg-do` marker(s), 1 `dg-require-effective-target` marker(s), attribute coverage, ABI stack-alignment coverage.
