# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-4-int128-runnable.c

## Purpose
This runnable variant validates VSX load, permute, count-trailing-zero, or `__int128` vector behavior depending on the specific file.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_xl`, `vec_xl_be`, `vec_perm`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 1 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `inttypes.h`, `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target int128 } */`; `/* { dg-require-effective-target p8vector_hw } */`. Compilation settings come from `/* { dg-options "-mvsx" } */`; `/* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-mvsx" } */`; `/* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */`
- Target gates: `/* { dg-require-effective-target int128 } */`; `/* { dg-require-effective-target p8vector_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
