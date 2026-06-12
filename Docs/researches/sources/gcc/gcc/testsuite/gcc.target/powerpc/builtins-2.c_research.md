# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-2.c

## Purpose
This runnable file checks a cluster of Power8 vector builtins by comparing computed results against explicit expected values.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_div`, `vec_mul`, `vec_splat`, `vec_ctf`, `vec_cts`, `vec_ctu`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target p8vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power8 " } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power8 " } */`
- Target gates: `/* { dg-require-effective-target p8vector_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
