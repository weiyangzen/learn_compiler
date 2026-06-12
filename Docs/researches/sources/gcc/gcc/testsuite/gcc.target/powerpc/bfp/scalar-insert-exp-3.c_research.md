# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-insert-exp-3.c

## Purpose
This compile-only test verifies that `scalar_insert_exp` is accepted for the operand form under test and lowers to the expected insert-exponent instruction.

## Important APIs/Data Structures
- Defined entry points: `insert_exponent`.
- Key builtins/intrinsics: `scalar_insert_exp`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`; `/* { dg-require-effective-target has_arch_ppc64 } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"xsiexpdp"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`; `/* { dg-require-effective-target has_arch_ppc64 } */`
- Assembler expectations: `"xsiexpdp"`
