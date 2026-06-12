# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-wfsxb-1.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `long-double-wfsxb-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile, run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down instruction selection for z14 long-double arithmetic helper kernels. The scenario is shaped by compiler options such as -O3 -march=z14 -mzarch. The visible callable surface is sub, main.

## Important APIs/data structures
- Function definitions in the file: sub, main.
- File-scope objects, TLS variables, or fixtures: x, y.
- Data-structure surface: typedefs TF.
- Direct include dependencies: <assert.h>.
- GCC attributes used as part of the contract: mode, TF, noipa.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly in this flow are sub, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z14 -mzarch.
- Source-level include dependencies: <assert.h>.
- Attribute and ABI-sensitive behavior depends on GCC honoring: mode, TF, noipa.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Attribute handling is part of the integration surface through mode, TF, noipa.

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do compile, run`.
- In-source build options: -O3 -march=z14 -mzarch.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
