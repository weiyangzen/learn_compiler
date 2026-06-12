# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtin-vec-sums-be-int.c

## Purpose
This compile-only test verifies that the endian-specific builtin `__builtin_altivec_vsumsws_be` still lowers to `vsumsws`.

## Important APIs/Data Structures
- Defined entry points: `test_vec_sums`.
- Key builtins/intrinsics: `__builtin_altivec_vsumsws_be`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_altivec } */`. Compilation settings come from `/* { dg-options "-maltivec -O2" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"vsumsws" 1`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-maltivec -O2" } */`
- Target gates: `/* { dg-require-effective-target powerpc_altivec } */`
- Assembler expectations: `"vsumsws" 1`
