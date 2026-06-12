# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial/s390-vec-length-epil-3.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `s390-vec-length-epil-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down epilogue-only vectorization using `vll`/`vstl` length-aware memory operations. The scenario is shaped by compiler options such as -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -fno-trapping-math, --param=vect-partial-vector-usage=1 --param=min-vect-loop-bound=0.

## Important APIs/data structures
- Direct include dependencies: "s390-vec-length-3.h".

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Final validation is delegated partly to scan directives such as \mvl\M, \mvst\M, \mvll\M, \mvstl\M, so DejaGNU checks compiler artifacts after compilation.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -fno-trapping-math, --param=vect-partial-vector-usage=1 --param=min-vect-loop-bound=0.
- Source-level include dependencies: "s390-vec-length-3.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially \mvl\M, \mvst\M, \mvll\M, \mvstl\M, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "s390-vec-length-3.h".

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit \mvl\M, \mvst\M, \mvll\M, \mvstl\M while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- Exact `vll`/`vstl` counts are sensitive to vectorizer heuristics and cleanup passes, which makes the tests valuable regressors but also somewhat brittle across intentional tuning.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -fno-trapping-math, --param=vect-partial-vector-usage=1 --param=min-vect-loop-bound=0.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not {\mvl\M} } } */, /* { dg-final { scan-assembler-not {\mvst\M} } } */, /* { dg-final { scan-assembler-times {\mvll\M} 14 } } */, /* { dg-final { scan-assembler-times {\mvstl\M} 7 } } */.
