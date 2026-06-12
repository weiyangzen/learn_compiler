# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-abi-align-1.c

## Purpose
This file is a GCC s390 testsuite compile-only testcase named `vec-abi-align-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector ABI calling-convention, alignment, attribute, struct, or varargs rules on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13.

## Important APIs/data structures
- Data-structure surface: typedefs vector_size, a.
- Direct include dependencies: <stddef.h>.
- GCC attributes used as part of the contract: vector_size, aligned, packed.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Source-level include dependencies: <stddef.h>.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size, aligned, packed.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Attribute handling is part of the integration surface through vector_size, aligned, packed.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
