# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-addc-u128.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `vec-addc-u128.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down S/390 zVector coverage for the `vec-addc-u128` scenario. The concrete callable surface in the file is test. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -mzvector -fno-asynchronous-unwind-tables.

## Important APIs/data structures
- Function definitions in the file: test.
- Direct include dependencies that provide the effective API: <vecintrin.h>.
- Builtins exercised directly by the testcase: __builtin_s390_vec_addc_u128.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Named entry points participating directly in this flow are test.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -mzvector -fno-asynchronous-unwind-tables.
- Source-level include dependencies: <vecintrin.h>.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_s390_vec_addc_u128 form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O3 -mzarch -march=z13 -mzvector -fno-asynchronous-unwind-tables.
- Expected diagnostic markers embedded in the source: return __builtin_s390_vec_addc_u128 (a, a); /* { dg-warning "is deprecated" } */.
