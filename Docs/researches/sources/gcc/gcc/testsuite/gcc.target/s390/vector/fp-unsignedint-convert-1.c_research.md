# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/fp-unsignedint-convert-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `fp-unsignedint-convert-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vectorized floating-point to unsigned-integer conversion instruction selection. The scenario is shaped by compiler options such as -O3 -march=z13 -mzarch. The visible callable surface is toulong, todouble.

## Important APIs/data structures
- Function definitions in the file: toulong, todouble.
- File-scope objects, TLS variables, or fixtures: longvec, doublevec.
- Data-structure surface: typedefs v2di, v2df.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Final validation is delegated partly to scan directives such as vclgdb\t%v24,%v24,0,5, vcdlgb\t%v24,%v24,0,0, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are toulong, todouble.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -march=z13 -mzarch.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vclgdb\t%v24,%v24,0,5, vcdlgb\t%v24,%v24,0,0, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vclgdb\t%v24,%v24,0,5, vcdlgb\t%v24,%v24,0,0 while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -march=z13 -mzarch.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vclgdb\t%v24,%v24,0,5" 1 } } */, /* { dg-final { scan-assembler-times "vcdlgb\t%v24,%v24,0,0" 1 } } */.
