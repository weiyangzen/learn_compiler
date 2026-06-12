# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/vararg-2.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `vararg-2.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are bar, test, foo, main.

## Important APIs/data structures
- Functions declared or defined in the file: bar, test, foo, main.
- Macro fixtures or symbolic constants: ALIGNMENT.
- File-scope objects or declaration anchors: global.
- GCC attributes that materially shape the testcase: aligned(ALIGNMENT.
- GCC builtins referenced directly: __builtin_strncpy, __builtin_alloca, __builtin_strncmp.

## Control flow
Execution pressure flows through bar, test, foo, main. Visible statement structure includes 5 `if`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Direct header dependencies: <stdarg.h>, "check.h". Builtin semantics matter for __builtin_strncpy, __builtin_alloca, __builtin_strncmp. Attribute parsing and propagation matter via aligned(ALIGNMENT. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run. `dg-skip-if` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/vararg-2.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Builtin folding and expansion are central, so front-end or middle-end refactors can change the exact shape this testcase expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 66 source lines, 945 bytes, 1 `dg-do` marker(s), 1 `dg-skip-if` marker(s), header/include coupling, builtin coverage, attribute coverage, ABI stack-alignment coverage.
