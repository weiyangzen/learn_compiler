# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-perm-merge-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec-perm-merge-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile, run target s390_z14_hw` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down ** qi_via_hi_hi: ** vmrhh %v24,%v24,%v26 ** br %r14. The concrete callable surface in the file is qi_via_hi_hi, qi_via_hi_lo, qi_via_si_hi, qi_via_si_lo, qi_via_di_hi, qi_via_di_lo, hi_via_si_hi, hi_via_si_lo, hi_via_di_hi, hi_via_di_lo, si_via_di_hi, si_via_di_lo, and 1 more. Scenario-shaping compiler options include -O3 -mzarch -march=z14 -mzvector --save-temps -fno-stack-protector.

## Important APIs/data structures
- Function definitions in the file: qi_via_hi_hi, qi_via_hi_lo, qi_via_si_hi, qi_via_si_lo, qi_via_di_hi, qi_via_di_lo, hi_via_si_hi, hi_via_si_lo, hi_via_di_hi, hi_via_di_lo, si_via_di_hi, si_via_di_lo, main.
- Data-structure surface: vector-oriented type tokens v16qi, v8hi, v4si.
- Direct include dependencies that provide the effective API: "vec-types.h".
- GCC attributes participating in semantics or code generation: noinline, noipa.
- Builtins exercised directly by the testcase: __builtin_abort.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 12 `for` loop(s), 12 `if` condition(s), 13 `return` site(s).
- Named entry points participating directly in this flow are qi_via_hi_hi, qi_via_hi_lo, qi_via_si_hi, qi_via_si_lo, qi_via_di_hi, qi_via_di_lo, hi_via_si_hi, hi_via_si_lo, hi_via_di_hi, hi_via_di_lo, si_via_di_hi, si_via_di_lo, and 1 more.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile, run target s390_z14_hw` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z14 -mzvector --save-temps -fno-stack-protector.
- Source-level include dependencies: "vec-types.h".
- Attribute parsing or optimization decisions depend on GCC honoring: noinline, noipa.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- It also depends on neighboring fixture headers such as "vec-types.h", which provide shared macros, typedefs, or loop bodies reused across related tests.
- Builtins like __builtin_abort form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through noinline, noipa.

## Risks
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do compile, run target s390_z14_hw`.
- In-source build options: -O3 -mzarch -march=z14 -mzvector --save-temps -fno-stack-protector.
- Final scan directives recorded in comments: /* { dg-final {check-function-bodies "**" "" } } */.
