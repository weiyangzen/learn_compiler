# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/vec-test-data-class-9.c

## Purpose
This runnable test validates vector classification of NaN, infinity, zero, and denormal values.

## Important APIs/Data Structures
- Defined entry points: `test_nan`, `test_infinity`, `test_zero`, `test_denormal`, `main`.
- Key builtins/intrinsics: `vec_test_data_class`, `scalar_insert_exp`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `altivec.h`, `stdlib.h`. Target gating is expressed through `/* { dg-require-effective-target has_arch_ppc64 } */`; `/* { dg-require-effective-target p9vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9" } */`.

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
