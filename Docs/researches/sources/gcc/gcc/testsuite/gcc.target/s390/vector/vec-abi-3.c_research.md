# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-abi-3.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `vec-abi-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector ABI calling-convention, alignment, attribute, struct, or varargs rules on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13. The visible callable surface is addA, addB, addC, addD, addE, addF.

## Important APIs/data structures
- Function definitions in the file: addA, addB, addC, addD, addE, addF.
- File-scope objects, TLS variables, or fixtures: a, b.
- Data-structure surface: typedefs vector_size, named aggregates A, B, C, D, E, F.
- GCC attributes used as part of the contract: vector_size, aligned.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `return` site(s).
- Final validation is delegated partly to scan directives such as vfadb\t%v24,%v24,%v26, vah\t%v24,%v\[0-9\]*,%v\[0-9\]*, vag\t%v24,%v\[0-9\]*,%v\[0-9\]*, vl\t%v\[0-9\]*,0\\(%r2\\), vl\t%v\[0-9\]*,0\\(%r3\\), vaf\t%v24,%v24,%v26, and 6 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are addA, addB, addC, addD, addE, addF.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size, aligned.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vfadb\t%v24,%v24,%v26, vah\t%v24,%v\[0-9\]*,%v\[0-9\]*, vag\t%v24,%v\[0-9\]*,%v\[0-9\]*, vl\t%v\[0-9\]*,0\\(%r2\\), vl\t%v\[0-9\]*,0\\(%r3\\), vaf\t%v24,%v24,%v26, vah\t%v24,%v24,%v26, vab\t%v24,%v\[0-9\]*,%v\[0-9\]*, and 4 more, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size, aligned.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vfadb\t%v24,%v24,%v26, vah\t%v24,%v\[0-9\]*,%v\[0-9\]*, vag\t%v24,%v\[0-9\]*,%v\[0-9\]*, vl\t%v\[0-9\]*,0\\(%r2\\), and 8 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vfadb\t%v24,%v24,%v26" 1 } } */, /* { dg-final { scan-assembler-times "vah\t%v24,%v\[0-9\]*,%v\[0-9\]*" 2 } } */, /* { dg-final { scan-assembler-times "vag\t%v24,%v\[0-9\]*,%v\[0-9\]*" 1 } } */, /* { dg-final { scan-assembler-times "vl\t%v\[0-9\]*,0\\(%r2\\)" 2 } } */, /* { dg-final { scan-assembler-times "vl\t%v\[0-9\]*,0\\(%r3\\)" 2 } } */, /* { dg-final { scan-assembler-times "vaf\t%v24,%v24,%v26" 1 } } */, and 6 more.
