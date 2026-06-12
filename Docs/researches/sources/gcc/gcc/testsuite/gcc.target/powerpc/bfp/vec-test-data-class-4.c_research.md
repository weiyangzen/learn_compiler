# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/vec-test-data-class-4.c

## Purpose
This negative compile test focuses on immediate-mask validation and target gating for `vec_test_data_class`.

## Important APIs/Data Structures
- Defined entry points: `get_data_class_flags`.
- Key builtins/intrinsics: `vec_test_data_class`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The file typically wraps one builtin call and relies on `dg-error` so that the expected compiler diagnostic becomes the success signal.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`.

## Integration Points
Front-end diagnostic matching is also part of the integration contract for this file.

## Risks
Diagnostic wording is part of the oracle, so message-text churn can fail the test without changing the underlying correctness check. The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Expected diagnostics: `argument 2 must be a literal between 0 and 127, inclusive`
