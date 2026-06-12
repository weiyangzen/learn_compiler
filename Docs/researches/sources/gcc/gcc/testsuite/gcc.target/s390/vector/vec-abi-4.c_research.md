# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-abi-4.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `vec-abi-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector ABI calling-convention, alignment, attribute, struct, or varargs rules on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13. The visible callable surface is foo.

## Important APIs/data structures
- Function definitions in the file: foo.
- Data-structure surface: typedefs v4qi.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 1 `return` site(s).
- Final validation is delegated partly to scan directives such as lde\t%.*,160\\\(%r15\\\), lde\t%.*,168\\\(%r15\\\), lde\t%.*,96\\\(%r15\\\), lde\t%.*,100\\\(%r15\\\), so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially lde\t%.*,160\\\(%r15\\\), lde\t%.*,168\\\(%r15\\\), lde\t%.*,96\\\(%r15\\\), lde\t%.*,100\\\(%r15\\\), which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit lde\t%.*,160\\\(%r15\\\), lde\t%.*,168\\\(%r15\\\), lde\t%.*,96\\\(%r15\\\), lde\t%.*,100\\\(%r15\\\) while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "lde\t%.*,160\\\(%r15\\\)" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "lde\t%.*,168\\\(%r15\\\)" 1 { target lp64 } } } */, /* { dg-final { scan-assembler-times "lde\t%.*,96\\\(%r15\\\)" 1 { target { ! lp64 } } } } */, /* { dg-final { scan-assembler-times "lde\t%.*,100\\\(%r15\\\)" 1 { target { ! lp64 } } } } */.
