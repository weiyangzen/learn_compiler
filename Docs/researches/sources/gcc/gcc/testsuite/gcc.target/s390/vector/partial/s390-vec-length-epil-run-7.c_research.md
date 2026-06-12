# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial/s390-vec-length-epil-run-7.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `s390-vec-length-epil-run-7.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector/partial`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down runtime validation of epilogue-only vectorization with load/store-with-length instructions. The scenario is shaped by compiler options such as -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -ffast-math -fno-trapping-math, --param=vect-partial-vector-usage=1.

## Important APIs/data structures
- Direct include dependencies: "s390-vec-length-run-7.h".

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -ffast-math -fno-trapping-math, --param=vect-partial-vector-usage=1.
- Source-level include dependencies: "s390-vec-length-run-7.h".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "s390-vec-length-run-7.h".

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.
- Exact `vll`/`vstl` counts are sensitive to vectorizer heuristics and cleanup passes, which makes the tests valuable regressors but also somewhat brittle across intentional tuning.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -march=z14 -O2 -ftree-vectorize -fno-vect-cost-model -ffast-math -fno-trapping-math, --param=vect-partial-vector-usage=1.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
