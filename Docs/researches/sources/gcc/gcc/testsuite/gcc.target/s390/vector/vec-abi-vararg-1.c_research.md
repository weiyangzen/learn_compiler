# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-abi-vararg-1.c

## Purpose
This file is a GCC s390 testsuite runtime testcase named `vec-abi-vararg-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector ABI calling-convention, alignment, attribute, struct, or varargs rules on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13 --save-temps. The visible callable surface is add, main.

## Important APIs/data structures
- Function definitions in the file: add, main.
- Data-structure surface: typedefs vector_size.
- Direct include dependencies: <stdarg.h>.
- GCC attributes used as part of the contract: vector_size, noinline.

## Control flow
- Execution prepares a narrow set of inputs, invokes the helper under test, and aborts or returns a nonzero code if the observable result diverges.
- Raw source flow-shaping constructs include 1 `if` condition(s), 2 `return` site(s).
- Final validation is delegated partly to scan directives such as vl\t%v\[0-9\]*,352\\(%r15\\), ld\t%v\[0-9\]*,368\\(%r15\\), vl\t%v\[0-9\]*,376\\(%r15\\), ld\t%v\[0-9\]*,392\\(%r15\\), vl\t%v\[0-9\]*,208\\(%r15\\), ld\t%v\[0-9\]*,224\\(%r15\\), and 2 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are add, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements s390_vx.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 --save-temps.
- Source-level include dependencies: <stdarg.h>.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size, noinline.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vl\t%v\[0-9\]*,352\\(%r15\\), ld\t%v\[0-9\]*,368\\(%r15\\), vl\t%v\[0-9\]*,376\\(%r15\\), ld\t%v\[0-9\]*,392\\(%r15\\), vl\t%v\[0-9\]*,208\\(%r15\\), ld\t%v\[0-9\]*,224\\(%r15\\), vl\t%v\[0-9\]*,232\\(%r15\\), ld\t%v\[0-9\]*,248\\(%r15\\), which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size, noinline.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vl\t%v\[0-9\]*,352\\(%r15\\), ld\t%v\[0-9\]*,368\\(%r15\\), vl\t%v\[0-9\]*,376\\(%r15\\), ld\t%v\[0-9\]*,392\\(%r15\\), and 4 more while hiding nearby correctness or profitability issues.
- Runtime coverage is small and hand-picked, so it proves the listed scenarios rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z13 --save-temps.
- Effective-target gating: s390_vx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "vl\t%v\[0-9\]*,352\\(%r15\\)" { target lp64 } } } */, /* { dg-final { scan-assembler "ld\t%v\[0-9\]*,368\\(%r15\\)" { target lp64 } } } */, /* { dg-final { scan-assembler "vl\t%v\[0-9\]*,376\\(%r15\\)" { target lp64 } } } */, /* { dg-final { scan-assembler "ld\t%v\[0-9\]*,392\\(%r15\\)" { target lp64 } } } */, /* { dg-final { scan-assembler "vl\t%v\[0-9\]*,208\\(%r15\\)" { target ilp32 } } } */, /* { dg-final { scan-assembler "ld\t%v\[0-9\]*,224\\(%r15\\)" { target ilp32 } } } */, and 2 more.
