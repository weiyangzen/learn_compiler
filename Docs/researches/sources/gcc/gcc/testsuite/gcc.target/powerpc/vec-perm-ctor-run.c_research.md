# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-perm-ctor-run.c

## Purpose
This runnable test validates the semantic results of the permutation helpers declared in `vec-perm-ctor.h`, including same-type and cross-type permutations whose byte-level interpretation depends on endianness.

## Important APIs/Data Structures
- Top-level entry points: `main`.

## Control Flow
`main` defines scalar inputs for every supported type, calls each helper from `vec-perm-ctor.h`, and checks every returned lane against the expected reconstruction of the source values. Cross-type cases branch on endianness because the byte reinterpretation is intentionally target-sensitive.

## Dependencies
- Headers included directly by this file: `vec-perm-ctor.h`, `stdlib.h`.
- Effective-target gates: `/* { dg-require-effective-target vsx_hw } */`.
- Target/compiler options: `/* { dg-options "-O2 -mvsx" } */`.
- The file depends on a sibling helper header to contribute most of the function bodies seen by GCC during compilation.

## Integration Points
The permutation tests are split across a helper header and driver files so the same helper bodies can be checked both semantically and in optimized dumps. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source. Because shared headers hide most of the behavior, a local change can silently affect many sibling tests at once.

## Test/Build Signals
- `/* { dg-do run } */`
- `/* { dg-require-effective-target vsx_hw } */`
- `/* { dg-options "-O2 -mvsx" } */`
