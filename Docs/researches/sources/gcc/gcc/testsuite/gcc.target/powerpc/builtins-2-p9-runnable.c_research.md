# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-2-p9-runnable.c

## Purpose
This runnable Power9 test validates parity-style vector builtins, including `__int128` coverage where enabled.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_parity_lsbb`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target p9vector_hw } */`; `/* { dg-require-effective-target int128 } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -O2" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -O2" } */`
- Target gates: `/* { dg-require-effective-target p9vector_hw } */`; `/* { dg-require-effective-target int128 } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
