# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/regparm-1.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `regparm-1.c`. It is driven by DejaGnu as a `run { target { { i?86-*-* x86_64-*-*` testcase with the compiler contract encoded in inline `dg-*` directives. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are test_nested, main.

## Important APIs/data structures
- Functions declared or defined in the file: test_nested, main.
- Macro fixtures or symbolic constants: ALIGNMENT.
- GCC attributes that materially shape the testcase: aligned(ALIGNMENT.

## Control flow
Execution pressure flows through test_nested, main. Visible statement structure includes 8 `if`, 4 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Direct header dependencies: "check.h". Attribute parsing and propagation matter via aligned(ALIGNMENT. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run { target { { i?86-*-* x86_64-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/regparm-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 60 source lines, 956 bytes, 1 `dg-do` marker(s), header/include coupling, attribute coverage, ABI stack-alignment coverage.
