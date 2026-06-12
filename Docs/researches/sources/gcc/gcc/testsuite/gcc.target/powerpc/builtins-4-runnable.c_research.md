# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-4-runnable.c

## Purpose
This runnable variant validates VSX load, permute, count-trailing-zero, or `__int128` vector behavior depending on the specific file.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_xl`, `vec_xl_be`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 13 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `inttypes.h`, `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target vsx_hw } */`. Compilation settings come from `/* { dg-options "-maltivec -mvsx" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-maltivec -mvsx" } */`
- Target gates: `/* { dg-require-effective-target vsx_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
