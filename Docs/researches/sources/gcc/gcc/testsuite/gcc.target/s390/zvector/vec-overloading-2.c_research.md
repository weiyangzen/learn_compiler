# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-overloading-2.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `vec-overloading-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Test whether overloading works as expected.. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -march=z13 -mzarch -mzvector.

## Important APIs/data structures
- Function definitions in the file: foo.
- File-scope objects, fixtures, or test buffers: v4si, uv4si, bv4si, v2di, uv2di, bv2di, v2df, intptr, uintptr, dblptr, ll, ull, cintptr, llptr, ullptr.
- Data-structure surface: vector-oriented type tokens __vector, v4si, uv4si, bv4si, v2di, uv2di, bv2di, v2df.
- Builtins exercised directly by the testcase: __builtin_s390_vec_scatter_element, __builtin_s390_vec_insert_and_zero, __builtin_s390_vec_load_pair.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z13 -mzarch -mzvector.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_s390_vec_scatter_element, __builtin_s390_vec_insert_and_zero, __builtin_s390_vec_load_pair form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -march=z13 -mzarch -mzvector.
- Expected diagnostic markers embedded in the source: __builtin_s390_vec_scatter_element (v4si, uv4si, uintptr, 0); /* { dg-error "invalid parameter combination for intrinsic" } */, __builtin_s390_vec_scatter_element (bv4si, uv4si, intptr, 0); /* { dg-error "invalid parameter combination for intrinsic" } */, __builtin_s390_vec_scatter_element (v4si, uv4si, cintptr, 0); /* { dg-error "invalid parameter combination for intrinsic" } */, __builtin_s390_vec_scatter_element (v2df, uv4si, intptr, 0); /* { dg-error "invalid parameter combination for intrinsic" } */, __builtin_s390_vec_scatter_element (v4si, uv4si, 0, 0); /* { dg-error "invalid parameter combination for intrinsic" } */, __builtin_s390_vec_scatter_element (v4si, uv4si, &v4si, 0); /* { dg-error "invalid parameter combination for intrinsic" } */, and 2 more.
