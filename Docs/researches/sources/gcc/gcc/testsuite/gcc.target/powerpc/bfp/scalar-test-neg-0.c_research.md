# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-test-neg-0.c

## Purpose
This compile-only test checks that `scalar_test_neg` lowers to the expected scalar test-data-class instruction.

## Important APIs/Data Structures
- Defined entry points: `test_neg`.
- Key builtins/intrinsics: `scalar_test_neg`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`, `stdbool.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"xststdcdp"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"xststdcdp"`
