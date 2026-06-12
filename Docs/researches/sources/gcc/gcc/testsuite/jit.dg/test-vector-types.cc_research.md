# Research: sources/gcc/gcc/testsuite/jit.dg/test-vector-types.cc
## Purpose
Tests vector arithmetic for pointer-based vector operands and also validates vector type compatibility queries.

## Important APIs/Data Structures
Uses host vector typedefs `v4si`, `v4ui`, and `v4f`, JIT vector types from `gcc_jit_type_get_vector`, helper `create_vec_fn` that computes `*c = *a OP *b`, and compatibility API `gcc_jit_compatible_types`.

## Control Flow
`create_code` emits twelve arithmetic functions across three vector types and four operators, then performs compatibility checks showing that differently typed vectors are incompatible while newly requested same-shape vector types are compatible. `verify_code` runs all generated functions and checks lane-wise results with template helpers.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and host vector typedef support.

## Integration Points
This is the type-centric companion to `test-vector-rvalues.cc`, combining runtime arithmetic with reflection on vector-type identity and compatibility.

## Risks
Compatibility caching or canonicalization bugs would show up here even if arithmetic itself works. Float division remains a separate correctness surface.

## Test/Build Signals
Signals are both compile-time compatibility assertions in `create_code` and runtime lane-by-lane validation of all generated vector arithmetic functions.
