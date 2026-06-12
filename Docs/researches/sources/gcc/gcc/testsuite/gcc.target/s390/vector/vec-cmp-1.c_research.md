# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-cmp-1.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `vec-cmp-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector compare lowering, including emulation for cases without a direct instruction. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13. The visible callable surface is f, g, h, i.

## Important APIs/data structures
- Function definitions in the file: f, g, h, i.
- Data-structure surface: typedefs v16qi, uv16qi, v8hi, uv8hi, v4si, uv4si, v2di, uv2di.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Final validation is delegated partly to scan directives such as vchlb, vchlh, vchlf, vchlg, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are f, g, h, i.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially vchlb, vchlh, vchlf, vchlg, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit vchlb, vchlh, vchlf, vchlg while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "vchlb" 1 } } */, /* { dg-final { scan-assembler-times "vchlh" 1 } } */, /* { dg-final { scan-assembler-times "vchlf" 1 } } */, /* { dg-final { scan-assembler-times "vchlg" 1 } } */.
