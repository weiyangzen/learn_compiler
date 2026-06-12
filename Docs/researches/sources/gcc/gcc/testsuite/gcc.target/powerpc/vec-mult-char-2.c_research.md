# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-mult-char-2.c

## Purpose
This file checks byte-vector multiplication semantics or code generation. One variant runs exact lane-by-lane products for signed and unsigned bytes, including wraparound and overflow cases; the other variant only compiles and verifies the instruction recipe chosen by the backend.

## Important APIs/Data Structures

## Control Flow
The file follows the standard GCC testsuite pattern: small wrappers or a compact `main` are used only to expose one backend behavior, with failures reported through `abort` or through DejaGNU assembler/dump scans rather than through a custom framework.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target powerpc_altivec } */`.
- Target/compiler options: `/* { dg-options "-maltivec" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile { target { powerpc*-*-* && vmx_hw } } } */`
- `/* { dg-options "-maltivec" } */`
- `/* { dg-require-effective-target powerpc_altivec } */`
- `/* { dg-final { scan-assembler-times "vmulesb" 2 } } */`
- `/* { dg-final { scan-assembler-times "vmulosb" 2 } } */`
- `/* { dg-final { scan-assembler-times {\m(?:v|xx)permr?\M} 2 } } */`
