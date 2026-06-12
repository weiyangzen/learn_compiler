# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-perm-ctor.c

## Purpose
This compile-only driver pulls in `vec-perm-ctor.h` and asks the optimizer to simplify constructor-fed `vec_perm` expressions. The final tree-dump check ensures the optimized representation no longer contains `VIEW_CONVERT_EXPR` noise.

## Important APIs/Data Structures

## Control Flow
This file has no runtime logic. It includes the helper header so tree optimization sees all of the `vec_perm` constructors and then relies on a final dump scan to assert that the simplification happened.

## Dependencies
- Headers included directly by this file: `vec-perm-ctor.h`.
- Effective-target gates: `/* { dg-require-effective-target powerpc_vsx } */`.
- Target/compiler options: `/* { dg-options "-O2 -mvsx -fdump-tree-optimized" } */`.
- The file depends on a sibling helper header to contribute most of the function bodies seen by GCC during compilation.

## Integration Points
The permutation tests are split across a helper header and driver files so the same helper bodies can be checked both semantically and in optimized dumps. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence. Because shared headers hide most of the behavior, a local change can silently affect many sibling tests at once.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O2 -mvsx -fdump-tree-optimized" } */`
- `/* { dg-require-effective-target powerpc_vsx } */`
- `/* { dg-final { scan-tree-dump-not "VIEW_CONVERT_EXPR" "optimized" } } */`
