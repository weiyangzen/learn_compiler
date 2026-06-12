# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/combine-shift-vec.c

## Purpose
This file is a GCC s390 testsuite compile-and-scan testcase named `combine-shift-vec.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down combination of vector shift idioms into tighter s390 vector instruction sequences. The scenario is shaped by compiler options such as -march=z13 -O1 -m64. The visible callable surface is vshiftlqi, vshiftlhi, vshiftlsi, vshiftldi, vshiftrqiu, vshiftrhiu, vshiftrsiu, vshiftrdiu, vshiftrqi, vshiftrhi, vshiftrsi, vshiftrdi.

## Important APIs/data structures
- Function definitions in the file: vshiftlqi, vshiftlhi, vshiftlsi, vshiftldi, vshiftrqiu, vshiftrhiu, vshiftrsiu, vshiftrdiu, vshiftrqi, vshiftrhi, vshiftrsi, vshiftrdi.
- Data-structure surface: typedefs v16qi, v8hi, v4si, v2di, uv16qi, uv8hi, uv4si, uv2di.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 12 `return` site(s).
- Final validation is delegated partly to scan directives such as veslb\t%v.+,%v.+,2.%r2, veslh\t%v.+,%v.+,3.%r2, veslf\t%v.+,%v.+,4.%r2, veslg\t%v.+,%v.+,5.%r2, vesrab\t%v.+,%v.+,2.%r2, vesrah\t%v.+,%v.+,3.%r2, and 9 more, so DejaGNU checks compiler artifacts after compilation.
- Named entry points participating directly in this flow are vshiftlqi, vshiftlhi, vshiftlsi, vshiftldi, vshiftrqiu, vshiftrhiu, vshiftrsiu, vshiftrdiu, vshiftrqi, vshiftrhi, vshiftrsi, vshiftrdi.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z13 -O1 -m64.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Its strongest integration point is artifact checking, especially veslb\t%v.+,%v.+,2.%r2, veslh\t%v.+,%v.+,3.%r2, veslf\t%v.+,%v.+,4.%r2, veslg\t%v.+,%v.+,5.%r2, vesrab\t%v.+,%v.+,2.%r2, vesrah\t%v.+,%v.+,3.%r2, vesraf\t%v.+,%v.+,4.%r2, vesrag\t%v.+,%v.+,5.%r2, and 7 more, which couples the testcase to s390 backend instruction selection, ABI lowering, or vectorizer output.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; GCC could still emit veslb\t%v.+,%v.+,2.%r2, veslh\t%v.+,%v.+,3.%r2, veslf\t%v.+,%v.+,4.%r2, veslg\t%v.+,%v.+,5.%r2, and 11 more while hiding nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=z13 -O1 -m64.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "veslb\t%v.+,%v.+,2.%r2" } } */, /* { dg-final { scan-assembler "veslh\t%v.+,%v.+,3.%r2" } } */, /* { dg-final { scan-assembler "veslf\t%v.+,%v.+,4.%r2" } } */, /* { dg-final { scan-assembler "veslg\t%v.+,%v.+,5.%r2" } } */, /* { dg-final { scan-assembler "vesrab\t%v.+,%v.+,2.%r2" } } */, /* { dg-final { scan-assembler "vesrah\t%v.+,%v.+,3.%r2" } } */, and 9 more.
