# Research: sources/gcc/gcc/testsuite/jit.dg/test-vector-perm.c
## Purpose
Exercises vector literal construction, indexed vector element access, and vector permutation.

## Important APIs/Data Structures
Uses host vector typedef `v4si`, JIT vector type from `gcc_jit_type_get_vector`, `gcc_jit_context_new_rvalue_from_vector`, `gcc_jit_context_new_vector_access`, and `gcc_jit_context_new_rvalue_vector_perm`.

## Control Flow
`create_code` emits `vector()` returning the element at index `2` from constant vector `{1,2,3,4}` and emits `vector_perm()` returning a permuted vector built from two input vectors and mask `{7,2,3,0}`. `verify_code` resolves both symbols, checks that `vector()` returns `3`, and compares the permuted result against `{8,3,4,1}`.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is specialized vector coverage for element extraction and permutation APIs beyond basic vector arithmetic.

## Risks
Vector lane numbering and permutation semantics are easy to mishandle, especially when the mask spans both source vectors.

## Test/Build Signals
Signals are runtime verification of both scalar vector access and the full four-lane permutation result.
