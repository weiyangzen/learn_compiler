# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-cmp-emu-1.c

## Purpose
This file is a GCC s390 testsuite compile-only testcase named `vec-cmp-emu-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define what backend artifact or runtime behavior counts as success. It exists to lock down vector compare lowering, including emulation for cases without a direct instruction. The scenario is shaped by compiler options such as -O2 -mzarch -march=z13. The visible callable surface is eq, ueq.

## Important APIs/data structures
- Function definitions in the file: eq, ueq.
- Data-structure surface: typedefs v1ti, uv1ti.
- GCC attributes used as part of the contract: vector_size.

## Control flow
- The file keeps control flow shallow so one backend transformation dominates the observable result.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Named entry points participating directly in this flow are eq, ueq.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements int128.
- In-source compiler-option dependencies: -O2 -mzarch -march=z13.
- Attribute and ABI-sensitive behavior depends on GCC honoring: vector_size.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- Attribute handling is part of the integration surface through vector_size.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mzarch -march=z13.
- Effective-target gating: int128.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */.
