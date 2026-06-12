# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bswap-run.c

## Purpose
This runnable file validates 16-, 32-, and 64-bit byte-swap builtins functionally across load, store, and register forms.

## Important APIs/Data Structures
- Defined entry points: `main`, `b16a`, `b16b`, `b16c`, `b32a`, `b32b`, `b32c`, `b64a`, `b64b`, `b64c`.
- Key builtins/intrinsics: `__builtin_bswap16`, `__builtin_bswap32`, `__builtin_bswap64`.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 5 explicit loop(s) to sweep multiple cases.

## Dependencies
Compilation settings come from `/* { dg-options "-O2 -std=gnu99" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target powerpc*-*-* } } */`
- Options: `/* { dg-options "-O2 -std=gnu99" } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
