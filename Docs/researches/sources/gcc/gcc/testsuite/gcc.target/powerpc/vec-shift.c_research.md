# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-shift.c

## Purpose
This compile-only regression test guards a past internal compiler error in vector shift expansion. It makes sure a widened scalar shift count is truncated correctly when GCC splats it into a byte-vector shift control operand.

## Important APIs/Data Structures
- Local typedefs and vector aliases: `typedef unsigned char v16ui __attribute__((vector_size(16)));`.

## Control Flow
The file is compile-only: each top-level function exists to force GCC to lower one recognizable idiom into target-specific instructions. The interesting control flow is therefore the sequence of independent helper functions (), not a runtime `main`.

## Dependencies
- Effective-target gates: `/* { dg-require-effective-target powerpc_altivec } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power7 -O2" } */`.

## Integration Points
The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile { target { powerpc*-*-* } } } */`
- `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`
- `/* { dg-options "-mdejagnu-cpu=power7 -O2" } */`
- `/* { dg-require-effective-target powerpc_altivec } */`
- `/* { dg-final { scan-assembler "vspltb" } } */`
- `/* { dg-final { scan-assembler "vslb" } } */`
