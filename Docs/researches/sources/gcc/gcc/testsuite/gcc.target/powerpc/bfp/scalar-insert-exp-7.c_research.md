# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-insert-exp-7.c

## Purpose
This negative compile test checks that Power9 scalar insert-exponent builtins are rejected when the architecture level, type form, or data model is unsupported.

## Important APIs/Data Structures
- Defined entry points: `insert_exponent`.
- Key builtins/intrinsics: `__builtin_vec_scalar_insert_exp`.
- Data layout notes: 128-bit scalar or vector forms are part of the coverage surface.

## Control Flow
The file typically wraps one builtin call and relies on `dg-error` so that the expected compiler diagnostic becomes the success signal.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power8 -mvsx" } */`.

## Integration Points
Front-end diagnostic matching is also part of the integration contract for this file.

## Risks
Diagnostic wording is part of the oracle, so message-text churn can fail the test without changing the underlying correctness check. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions. The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power8 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`
- Expected diagnostics: `'__builtin_vsx_scalar_insert_exp_q' requires`
