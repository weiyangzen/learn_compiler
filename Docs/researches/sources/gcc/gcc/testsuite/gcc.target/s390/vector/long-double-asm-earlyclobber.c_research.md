# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/long-double-asm-earlyclobber.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `long-double-asm-earlyclobber.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile, run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down inline-assembly constraints and register movement rules for z14 vector long double values. The scenario is shaped by compiler options such as -O3 -march=z14 -mzarch. The visible callable surface is main.

## Important APIs/data structures
- Function definitions in the file: main.
- Direct include dependencies: <assert.h>, <stdint.h>.
- Inline-assembly templates or opcode fragments: lzxr\t%0\n.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Named entry points participating directly in this flow are main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z14 -mzarch.
- Source-level include dependencies: <assert.h>, <stdint.h>.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.

## Risks
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.
- Inline assembly and exact opcode expectations are brittle against harmless register-allocation or scheduling changes.

## Test/build signals
- Primary harness mode: `dg-do compile, run`.
- In-source build options: -O3 -march=z14 -mzarch.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
