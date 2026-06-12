# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-test-data-class-12.c

## Purpose
This runnable test validates scalar floating-point classification through `scalar_test_data_class` on NaN, infinity, zero, or denormal inputs.

## Important APIs/Data Structures
- Defined entry points: `test_denormal`, `main`.
- Key builtins/intrinsics: `scalar_test_data_class`, `scalar_insert_exp`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `altivec.h`, `stdbool.h`, `stdlib.h`. Target gating is expressed through `/* { dg-require-effective-target has_arch_ppc64 } */`; `/* { dg-require-effective-target p9vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9" } */`
- Target gates: `/* { dg-require-effective-target has_arch_ppc64 } */`; `/* { dg-require-effective-target p9vector_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
