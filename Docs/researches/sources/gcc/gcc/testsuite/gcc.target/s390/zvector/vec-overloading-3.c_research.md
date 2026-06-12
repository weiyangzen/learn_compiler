# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-overloading-3.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `vec-overloading-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Check for error messages supposed to be issued during overloading.. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -march=z13 -mzarch -mzvector.

## Important APIs/data structures
- Function definitions in the file: foo.
- File-scope objects, fixtures, or test buffers: v4si, uv4si, intptr, ull, ucintptr.
- Data-structure surface: vector-oriented type tokens __vector, v4si, uv4si.
- Builtins exercised directly by the testcase: __builtin_s390_vec_gather_element.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z13 -mzarch -mzvector.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_s390_vec_gather_element form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -march=z13 -mzarch -mzvector.
- Expected diagnostic markers embedded in the source: __builtin_s390_vec_gather_element (uv4si, uv4si, ucintptr, 256); /* { dg-error "constant argument 4 for builtin.*is out of range for target type" } */, __builtin_s390_vec_gather_element (uv4si, uv4si, ucintptr, 5); /* { dg-error "constant argument 4 for builtin.*is out of range" } */.
