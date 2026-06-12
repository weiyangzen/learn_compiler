# Research: sources/gcc/gcc/testsuite/jit.dg/test-vector-rvalues.cc
## Purpose
Tests vector rvalue construction from scalar parameters and vector arithmetic across signed-int, unsigned-int, and float vector types.

## Important APIs/Data Structures
Host typedefs `v4si`, `v4ui`, and `v4f` mirror JIT vector types produced by `gcc_jit_type_get_vector`. Helper `create_vec_fn` builds functions that construct a local vector `pqrs = {p,q,r,s}` and compute `*dst = *lhs OP pqrs` for add, sub, mult, and div.

## Control Flow
`create_code` creates twelve exported functions covering three vector element types times four arithmetic operators. Template helpers in the host verifier initialize test vectors, call each generated function, and compare lane-wise results, with a float-specialized division checker using `CHECK_DOUBLE_VALUE`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and host vector typedef support.

## Integration Points
This test joins vector-type reflection, vector constant construction from scalar rvalues, dereference of vector pointers, and arithmetic lowering.

## Risks
Vector arithmetic semantics differ by element type, and float division needs tolerant comparison. Constructing vectors from parameter rvalues is the specific path under scrutiny.

## Test/Build Signals
Signals are lane-by-lane runtime validation for all twelve generated vector operations.
