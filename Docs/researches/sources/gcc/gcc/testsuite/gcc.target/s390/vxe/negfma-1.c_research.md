# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vxe/negfma-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `negfma-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vxe`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 Vector Enhancements Facility scenario. It exists to lock down S/390 Vector Enhancements Facility coverage for the `negfma-1` scenario. The concrete callable surface in the file is neg_vfnmasb, neg_vfnmadb, neg_wfnmaxb, neg_vfnmssb, neg_vfnmsdb, neg_wfnmsxb. Scenario-shaping compiler options include -O3 -mzarch -march=arch12.

## Important APIs/data structures
- Function definitions in the file: neg_vfnmasb, neg_vfnmadb, neg_wfnmaxb, neg_vfnmssb, neg_vfnmsdb, neg_wfnmsxb.
- Data-structure surface: typedefs v4sf, v2df, v1tf, vector-oriented type tokens v4sf, vector_size, v2df, v1tf.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `return` site(s).
- Final validation is partly delegated to scan directives such as vfnmasb\t%v24,%v24,%v26,%v28, vfnmadb\t%v24,%v24,%v26,%v28, wfnmaxb\t%v24,%v24,%v26,%v28, vfnmssb\t%v24,%v24,%v26,%v28, vfnmsdb\t%v24,%v24,%v26,%v28, wfnmsxb\t%v24,%v24,%v26,%v28, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are neg_vfnmasb, neg_vfnmadb, neg_wfnmaxb, neg_vfnmssb, neg_vfnmsdb, neg_wfnmsxb.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=arch12.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 Vector Enhancements Facility pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vfnmasb\t%v24,%v24,%v26,%v28, vfnmadb\t%v24,%v24,%v26,%v28, wfnmaxb\t%v24,%v24,%v26,%v28, vfnmssb\t%v24,%v24,%v26,%v28, vfnmsdb\t%v24,%v24,%v26,%v28, wfnmsxb\t%v24,%v24,%v26,%v28, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vfnmasb\t%v24,%v24,%v26,%v28, vfnmadb\t%v24,%v24,%v26,%v28, wfnmaxb\t%v24,%v24,%v26,%v28, vfnmssb\t%v24,%v24,%v26,%v28, and 2 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=arch12.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vfnmasb\t%v24,%v24,%v26,%v28" 1 } } */, /* { dg-final { scan-assembler-times "vfnmadb\t%v24,%v24,%v26,%v28" 1 } } */, /* { dg-final { scan-assembler-times "wfnmaxb\t%v24,%v24,%v26,%v28" 1 } } */, /* { dg-final { scan-assembler-times "vfnmssb\t%v24,%v24,%v26,%v28" 1 } } */, /* { dg-final { scan-assembler-times "vfnmsdb\t%v24,%v24,%v26,%v28" 1 } } */, /* { dg-final { scan-assembler-times "wfnmsxb\t%v24,%v24,%v26,%v28" 1 } } */.
