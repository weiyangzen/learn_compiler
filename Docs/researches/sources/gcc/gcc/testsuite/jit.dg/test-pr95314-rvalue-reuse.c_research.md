# Research: sources/gcc/gcc/testsuite/jit.dg/test-pr95314-rvalue-reuse.c
## Purpose
Regression test for reuse of an rvalue derived from a global address across multiple generated functions and calls.

## Important APIs/Data Structures
Creates internal global `pr95314_global`, takes its address once as `global_ref`, imports `puts`, and generates three internal functions plus exported `pr95314_outer`. Important APIs are `gcc_jit_lvalue_get_address`, `gcc_jit_context_new_cast`, `gcc_jit_context_new_call`, and iterative function construction.

## Control Flow
`create_code` computes `global_ref` a single time, reuses it to create call arguments in three internal functions, and then emits `pr95314_outer` that calls all three helpers in sequence. `verify_code` only checks that the outer symbol can be retrieved from the result.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This targets internal object reuse inside the JIT IR graph, especially where the same address-derived rvalue feeds multiple downstream nodes and functions.

## Risks
Rvalue reuse bugs can surface as stale ownership, duplicated object insertion, or invalid reproducer/debug handling. Because the test does not execute the generated code, its main strength is structural compile coverage.

## Test/Build Signals
The signal is successful compilation and successful code lookup for `pr95314_outer`.
