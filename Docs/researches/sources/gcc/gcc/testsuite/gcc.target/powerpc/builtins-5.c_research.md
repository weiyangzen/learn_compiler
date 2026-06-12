# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-5.c

## Purpose
This compile-only file isolates `vec_or` so low-optimization `xxlor` generation can be measured without unrelated instruction noise.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_or`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power8 -mvsx -O0 -dp" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"xxlor" 6`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power8 -mvsx -O0 -dp" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"xxlor" 6`
