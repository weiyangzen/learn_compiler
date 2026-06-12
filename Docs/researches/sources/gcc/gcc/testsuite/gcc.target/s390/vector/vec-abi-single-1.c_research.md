# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-abi-single-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `vec-abi-single-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector ABI calling-convention, alignment, attribute, struct, or varargs rules on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13. The visible callable surface is foo1, foo2, foo3, foo4, foo5, foo6, foo7.

## Important APIs/data structures
- Function definitions in the file: foo1, foo2, foo3, foo4, foo5, foo6, foo7.
- Data-structure surface: typedefs v4si, v1qi, v1hi, v1si, v1di, v1sf, v1df, v1tf.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 7 `return` site(s).
- Final validation is delegated partly to scan directives such as vlr\t%v24,%v26, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are foo1, foo2, foo3, foo4, foo5, foo6, foo7.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vlr\t%v24,%v26, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vlr\t%v24,%v26 while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vlr\t%v24,%v26" 7 } } */.
