# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3-runnable.c

## Purpose
This runnable variant validates vector builtin semantics with explicit expected lane values for the operations covered in the file.

## Important APIs/Data Structures
- Defined entry points: `test_int_result`, `test_unsigned_int_result`, `test_ll_int_result`, `test_ll_unsigned_int_result`, `test_result_sp`, `test_result_dp`, `main`.
- Key builtins/intrinsics: `vec_doublee`, `vec_doubleo`, `vec_doublel`, `vec_doubleh`, `vec_float`, `vec_floate`, `vec_floato`, `vec_signed`, `vec_signede`, `vec_signedo`, and 3 more.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 4 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target vsx_hw } */`. Compilation settings come from `/* { dg-options "-maltivec -mvsx" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target { vsx_hw } } } */`
- Options: `/* { dg-options "-maltivec -mvsx" } */`
- Target gates: `/* { dg-require-effective-target vsx_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
