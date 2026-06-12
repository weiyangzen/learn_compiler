# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-abi-vararg-2.c

## Purpose
This file is a GCC s390 testsuite diagnostic testcase named `vec-abi-vararg-2.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector ABI calling-convention, alignment, attribute, struct, or varargs rules on s390. The scenario is shaped by compiler options such as -O3 -mzarch -march=z13 -Wno-implicit-function-declaration. The visible callable surface is bar1, bar2, bar3, bar4, bar5, bar6.

## Important APIs/data structures
- Function definitions in the file: bar1, bar2, bar3, bar4, bar5, bar6.
- Data-structure surface: typedefs vector_size.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 6 `return` site(s).
- Named entry points participating directly in this flow are bar1, bar2, bar3, bar4, bar5, bar6.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -Wno-implicit-function-declaration.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13 -Wno-implicit-function-declaration.
- Expected diagnostic markers embedded in the source: int bar6 (v2di a) { return foo4 (1, a); } /* { dg-error "vector argument passed to unprototyped function" } */.
