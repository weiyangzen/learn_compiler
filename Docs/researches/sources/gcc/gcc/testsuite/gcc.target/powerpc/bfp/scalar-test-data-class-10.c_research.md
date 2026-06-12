# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-test-data-class-10.c

## Purpose
This test checks front-end validation for `scalar_test_data_class`, especially immediate-mask constraints and target gating.

## Important APIs/Data Structures
- Defined entry points: `test_data_class`.
- Key builtins/intrinsics: `scalar_test_data_class`.
- Data layout notes: 128-bit scalar or vector forms are part of the coverage surface.

## Control Flow
The file typically wraps one builtin call and relies on `dg-error` so that the expected compiler diagnostic becomes the success signal.

## Dependencies
Headers: `altivec.h`, `stdbool.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`.

## Integration Points
Front-end diagnostic matching is also part of the integration contract for this file.

## Risks
Diagnostic wording is part of the oracle, so message-text churn can fail the test without changing the underlying correctness check. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions. The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`
- Expected diagnostics: `argument 2 must be a literal between 0 and 127, inclusive`
