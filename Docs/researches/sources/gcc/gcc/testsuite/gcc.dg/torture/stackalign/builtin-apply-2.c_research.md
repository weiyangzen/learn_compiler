# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/builtin-apply-2.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `builtin-apply-2.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as PR target/12503, Origin: <pierre.nguyen-tuong@asim.lip6.fr>. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are foo, bar, main.

## Important APIs/data structures
- Functions declared or defined in the file: foo, bar, main.
- `extern` contracts relied on from the harness or libc: abort.
- Macro fixtures or symbolic constants: INTEGER_ARG, STACK_ARGUMENTS_SIZE.
- GCC builtins referenced directly: __builtin_apply, __builtin_apply_args.

## Control flow
Execution pressure flows through foo, bar, main. Visible statement structure includes 4 `if`, 1 `for`, 1 `while`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Builtin semantics matter for __builtin_apply, __builtin_apply_args. The file expects companion definitions from the harness, runtime, or libc for abort. Target capability gating requires untyped_assembly. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. `dg-skip-if` appears 2 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/builtin-apply-2.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 49 source lines, 1514 bytes, 1 `dg-do` marker(s), 1 `dg-require-effective-target` marker(s), 2 `dg-skip-if` marker(s), builtin coverage, ABI stack-alignment coverage.
