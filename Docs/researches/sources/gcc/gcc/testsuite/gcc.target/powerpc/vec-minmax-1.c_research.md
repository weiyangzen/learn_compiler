# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-minmax-1.c

## Purpose
This compile-only test checks how scalar float and double min/max expressions built from Altivec/VSX intrinsics are lowered on Power9. The exact expectation changes with fast-math: one variant wants vector min/max instructions, while the other allows scalar compare/minmax code generation.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_min`, `vec_promote`, `vec_extract`, `vec_max`.

## Control Flow
The file is compile-only: each top-level function exists to force GCC to lower one recognizable idiom into target-specific instructions. The interesting control flow is therefore the sequence of independent helper functions (), not a runtime `main`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target powerpc_vsx } */`.
- Target/compiler options: `/* { dg-options "-O2 -mdejagnu-cpu=power9 -mvsx" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O2 -mdejagnu-cpu=power9 -mvsx" } */`
- `/* { dg-require-effective-target powerpc_vsx } */`
- `/* { dg-final { scan-assembler-times {\mxvmaxdp\M} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mxvmaxsp\M} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mxvmindp\M} 1 } } */`
- `/* { dg-final { scan-assembler-times {\mxvminsp\M} 1 } } */`
