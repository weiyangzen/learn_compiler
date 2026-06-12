# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/imm-range-error-1.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `imm-range-error-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Using the resolved low-level builtins here makes the errors to be triggered from s390_expand_builtin. Otherwise they would come from the parser already preventing other errors from showing up.. The concrete callable surface in the file is main. Scenario-shaping compiler options include -O3 -mzarch -march=z14 -mzvector.

## Important APIs/data structures
- Function definitions in the file: main.
- File-scope objects, fixtures, or test buffers: q, h, s, d.
- Data-structure surface: vector-oriented type tokens __vector.
- Direct include dependencies that provide the effective API: <vecintrin.h>.
- Builtins exercised directly by the testcase: __builtin_s390_vec_msum_u128, __builtin_s390_vrepb, __builtin_s390_vreph, __builtin_s390_vrepf, __builtin_s390_vrepg, __builtin_s390_vpdi.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Named entry points participating directly in this flow are main.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_s390_vec_msum_u128, __builtin_s390_vrepb, __builtin_s390_vreph, __builtin_s390_vrepf, __builtin_s390_vrepg, __builtin_s390_vpdi form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector.
- Expected diagnostic markers embedded in the source: vec_msum_u128 (d, d, q, 5); /* { dg-error "constant argument 4 for builtin '__builtin_s390_vec_msum_u128' is invalid \\(0, 4, 8, 12\\)" } */, __builtin_s390_vrepb (q, 17); /* { dg-error "constant argument 2 for builtin '__builtin_s390_vrepb' is out of range \\(0-15\\)" } */, __builtin_s390_vreph (h, 8); /* { dg-error "constant argument 2 for builtin '__builtin_s390_vreph' is out of range \\(0-7\\)" } */, __builtin_s390_vrepf (s, 4); /* { dg-error "constant argument 2 for builtin '__builtin_s390_vrepf' is out of range \\(0-3\\)" } */, __builtin_s390_vrepg (d, 2); /* { dg-error "constant argument 2 for builtin '__builtin_s390_vrepg' is out of range \\(0-1\\)" } */, __builtin_s390_vpdi (d, d, 4); /* { dg-error "constant argument 3 for builtin '__builtin_s390_vpdi' is out of range \\(0-3\\)" } */.
