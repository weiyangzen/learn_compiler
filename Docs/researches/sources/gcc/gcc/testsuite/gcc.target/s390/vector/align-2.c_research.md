# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/align-2.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `align-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down memory alignment hints taken from vector type alignment rather than individual declarations. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13. The visible callable surface is foo.

## Important APIs/data structures
- Function definitions in the file: foo.
- File-scope objects, TLS variables, or fixtures: a4, a8, a16, a32.
- Data-structure surface: typedefs v4si_4, v4si_8, v4si_16, v4si_32.
- GCC attributes used as part of the contract: vector_size, aligned.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Final validation is delegated partly to scan directives such as vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n, vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4\n, vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n, vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size, aligned.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n, vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4\n, vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n, vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size, aligned.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n, vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4\n, vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n, vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4 while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n" 1 } } */, /* { dg-final { scan-assembler-times "vl\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4\n" 2 } } */, /* { dg-final { scan-assembler-times "vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),3\n" 1 } } */, /* { dg-final { scan-assembler-times "vst\t%v\[0-9\]*,\[0-9\]*\\(%r\[0-9\]*\\),4" 2 } } */.
