# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-init-10.c

## Purpose
This file tests vector initialization and splat construction, either by executing constructors at runtime and checking extracted elements or by compiling small constructor helpers to pin down the exact PowerPC code shape used to build vectors from scalars.

## Important APIs/Data Structures
- Top-level entry points: `testu`, `tests`.

## Control Flow
The compile-only variants are intentionally tiny. A single helper such as `merge`, `splat`, `testu`, or `tests` constructs a vector from scalar arguments so the backend can be checked for a very specific instruction sequence.

## Dependencies
- Effective-target gates: `/* { dg-require-effective-target lp64 } */` `/* { dg-require-effective-target powerpc_vsx } */`.
- Target/compiler options: `/* { dg-options "-O2 -mdejagnu-cpu=power8 -mvsx" } */`.

## Integration Points
The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O2 -mdejagnu-cpu=power8 -mvsx" } */`
- `/* { dg-require-effective-target lp64 } */`
- `/* { dg-require-effective-target powerpc_vsx } */`
- `/* { dg-final { scan-assembler-not {\msldi\M} } } */`
- `/* { dg-final { scan-assembler-not {\mor\M} } } */`
- `/* { dg-final { scan-assembler-times {\mrldimi\M} 4 } } */`
