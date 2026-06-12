# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-cmp-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `vec-cmp-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Similiar to vec-cmp-1.c but requires that s390_canonicalize_comparison is able to merge the two nested compares.. The concrete callable surface in the file is all_eq_double, all_ne_double, all_gt_double, all_lt_double, all_ge_double, all_le_double, any_eq_double, any_ne_double, any_gt_double, any_lt_double, any_ge_double, any_le_double, and 12 more. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -mzvector -fno-asynchronous-unwind-tables.

## Important APIs/data structures
- Function definitions in the file: all_eq_double, all_ne_double, all_gt_double, all_lt_double, all_ge_double, all_le_double, any_eq_double, any_ne_double, any_gt_double, any_lt_double, any_ge_double, any_le_double, all_eq_int, all_ne_int, all_gt_int, all_lt_int, and 8 more.
- File-scope objects, fixtures, or test buffers: g.
- Direct include dependencies that provide the effective API: <vecintrin.h>.
- GCC attributes participating in semantics or code generation: noinline, noclone.
- Builtins exercised directly by the testcase: __builtin_expect.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 24 `if` condition(s).
- Named entry points participating directly in this flow are all_eq_double, all_ne_double, all_gt_double, all_lt_double, all_ge_double, all_le_double, any_eq_double, any_ne_double, any_gt_double, any_lt_double, any_ge_double, any_le_double, and 12 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -mzvector -fno-asynchronous-unwind-tables.
- Source-level include dependencies: <vecintrin.h>.
- Attribute parsing or optimization decisions depend on GCC honoring: noinline, noclone.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Builtins like __builtin_expect form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through noinline, noclone.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O3 -mzarch -march=z13 -mzvector -fno-asynchronous-unwind-tables.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times all_eq_double:\n\tvfcedbs\t%v\[0-9\]*,%v24,%v26\n\tbner\t%r14\n 1 } } */, /* { dg-final { scan-assembler-times all_ne_double:\n\tvfcedbs\t%v\[0-9\]*,%v24,%v26\n\tbler\t%r14\n 1 } } */, /* { dg-final { scan-assembler-times all_gt_double:\n\tvfchdbs\t%v\[0-9\]*,%v24,%v26\n\tbner\t%r14\n 1 } } */, /* { dg-final { scan-assembler-times all_lt_double:\n\tvfchdbs\t%v\[0-9\]*,%v26,%v24\n\tbner\t%r14\n 1 } } */, /* { dg-final { scan-assembler-times all_ge_double:\n\tvfchedbs\t%v\[0-9\]*,%v24,%v26\n\tbner\t%r14\n 1 } } */, /* { dg-final { scan-assembler-times all_le_double:\n\tvfchedbs\t%v\[0-9\]*,%v26,%v24\n\tbner\t%r14\n 1 } } */, and 18 more.
