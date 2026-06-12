# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-_Bool.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-_Bool.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `vec-_Bool` scenario. Scenario-shaping compiler options include -march=z13 -mzvector.

## Important APIs/data structures
- File-scope objects, fixtures, or test buffers: bc, bs, bi, bll.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z13 -mzvector.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=z13 -mzvector.
- The main success signal is successful compilation, linking, or execution under the requested target options, with little extra post-processing.
