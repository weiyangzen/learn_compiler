# Research: sources/gcc/gcc/testsuite/jit.dg/test-nested-loops.c
## Purpose
Builds a straightforward nested-loop numeric kernel to test CFG construction, array indexing, and floating-point arithmetic.

## Important APIs/Data Structures
Uses scalar `double`, pointer-to-`double`, and `int` JIT types. The main APIs are `gcc_jit_context_new_comparison`, `gcc_jit_context_new_array_access`, `gcc_jit_context_new_binary_op`, local creation for `result`, `i`, and `j`, and explicit block-to-block jumps.

## Control Flow
`create_code` emits `test_nested_loops(n, a, b)` with entry initialization, an outer loop over `i`, an inner loop over `j`, accumulation of `a[i] * b[j]`, and a final return. `verify_code` runs the generated function on fixed arrays and checks for the expected sum `3025.0`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard headers for local test data.

## Integration Points
This integrates loop CFG building with array lvalue access and mixed control/data flow in the generated function body.

## Risks
Nested loop edges and index expressions are common sources of off-by-one or dominance bugs. Floating-point accumulation also depends on correct element addressing and multiplication lowering.

## Test/Build Signals
The runtime signal is numeric equality against a deterministic host-side expectation, plus a harness note that prints the computed result.
