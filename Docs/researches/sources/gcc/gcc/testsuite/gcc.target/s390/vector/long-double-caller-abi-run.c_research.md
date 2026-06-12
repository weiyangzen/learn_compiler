# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-caller-abi-run.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `long-double-caller-abi-run.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile, run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down caller-side assembly and runtime coverage for z14 vector long double ABI support. The scenario is shaped by compiler options such as -O3 -march=z14 -mzarch.

## Important APIs/data structures
- Direct include dependencies: "long-double-callee-abi-scan.c", "long-double-caller-abi-scan.c".

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z14 -mzarch.
- Source-level include dependencies: "long-double-callee-abi-scan.c", "long-double-caller-abi-scan.c".

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Neighboring fixture headers or sibling source inclusions provide shared scaffolding via "long-double-callee-abi-scan.c", "long-double-caller-abi-scan.c".

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do compile, run`.
- In-source build options: -O3 -march=z14 -mzarch.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
