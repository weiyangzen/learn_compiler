# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-copysign-execute.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `vec-copysign-execute.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down runtime-correctness of vectorized `copysign` and `copysignf` expansion. The scenario is shaped by compiler options such as -O2 -ftree-vectorize -mzarch -march=z13. The visible callable surface is foo, check, foof, checkf, main.

## Important APIs/data structures
- Function definitions in the file: foo, check, foof, checkf, main.
- File-scope objects, TLS variables, or fixtures: N.
- Local macro definitions shaping semantics: N.
- Direct include dependencies: <math.h>, <assert.h>.
- GCC attributes used as part of the contract: optimize, no, tree, vectorize, __target__, arch, z14.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 4 `for` loop(s), 1 `return` site(s).
- Named entry points participating directly in this flow are foo, check, foof, checkf, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements none.
- In-source compiler-option dependencies: -O2 -ftree-vectorize -mzarch -march=z13.
- Source-level include dependencies: <math.h>, <assert.h>.
- Local macro definitions that shape the testcase: N.
- Attribute and ABI-sensitive behavior depends on GCC honoring: optimize, no, tree, vectorize, __target__, arch, z14.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Attribute handling is part of the integration surface through optimize, no, tree, vectorize, __target__, arch, z14.

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O2 -ftree-vectorize -mzarch -march=z13.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
