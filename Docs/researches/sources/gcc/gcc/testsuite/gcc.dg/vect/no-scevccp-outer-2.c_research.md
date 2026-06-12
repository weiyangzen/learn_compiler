# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/no-scevccp-outer-2.c

## Purpose
This file is a GCC testsuite vectorization regression isolated from SCEV CCP for `no-scevccp-outer-2.c`. DejaGnu drives it as a `compile` testcase, with the compile or run contract recorded inline through `dg-*` directives. It intentionally disables scalar-evolution CCP so the testcase stresses the vectorizer's own loop-shape reasoning instead of depending on earlier canonicalization. Compiler-shaping options include -fno-tree-scev-cprop. Target gating requires vect_int.

## Important APIs/data structures
- Macro fixtures or code generators: N.

## Control flow
Visible statement structure includes 2 `for`, 1 `return`. Post-compile validation also inspects emitted dumps or assembly via patterns such as OUTER LOOP VECTORIZED.

## Dependencies
Target capability gating requires vect_int. Compiler configuration dependencies are selected with -fno-tree-scev-cprop. Otherwise the file is mostly self-contained and depends on the `gcc.dg/vect` harness plus the vectorizer and adjacent optimization passes the source pattern activates.

## Integration points
`dg-do` contributes compile. `dg-additional-options` contributes -fno-tree-scev-cprop. `dg-require-effective-target` appears 1 time(s) to gate the target or validate final compiler behavior. `dg-final` appears 1 time(s) to gate the target or validate final compiler behavior. Artifact checks scan for patterns such as OUTER LOOP VECTORIZED. The path `sources/gcc/gcc/testsuite/gcc.dg/vect/no-scevccp-outer-2.c` participates through the standard `gcc.dg/vect` DejaGnu harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, ISA, runtime, or ABI sensitivity. Any scan over dumps or assembly is brittle against pass renaming, formatting churn, and backend spelling changes. The main risk is regression drift in the exact historical vectorizer corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 20 source lines, 362 bytes, 1 `dg-do` marker(s), 1 `dg-additional-options` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-final` marker(s), artifact scan coverage, vectorization regression coverage.
