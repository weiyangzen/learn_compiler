# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3-runnable-p8.c

## Purpose
This compile-only Power8 test checks packing, popcount, multiply-even/odd, multiply-round-add, and negate builtin mappings.

## Important APIs/Data Structures
- Defined entry points: `test_int_result`, `test_unsigned_int_result`, `test_result_sp`, `main`.
- Key builtins/intrinsics: `vec_signed2`, `vec_unsigned2`, `vec_float2`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 2 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target p8vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power8" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power8" } */`
- Target gates: `/* { dg-require-effective-target p8vector_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
